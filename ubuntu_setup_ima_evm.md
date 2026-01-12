# **Giai đoạn 1: Chuẩn bị môi trường cho IMA và EVM**
## **Bước 1: Cài đặt các công cụ**
### **Cài đặt các gói cần thiết**

```
sudo apt update
sudo apt install ima-evm-utils keyutils
```
### **Tạo thư mục chứa khóa**

```
sudo mkdir -p /etc/keys
cd /etc/keys
```

## **Bước 2: Chuẩn bị các khóa cần thiết cho hệ thống**
### **2.1 Chuẩn bị khóa IMA**
#### **2.1.1 Chuẩn bị file cấu hình cho việc tạo khóa**

```
sudo nano x509_evm.genkey
```

```
[ req ]
default_bits = 1024
distinguished_name = req_distinguished_name
prompt = no
string_mask = utf8only
x509_extensions = myexts

[ req_distinguished_name ]
O = Magrathea
CN = Glacier signing key
emailAddress = slartibartfast@magrathea.h2g2

[ myexts ]
basicConstraints=critical,CA:FALSE
keyUsage=digitalSignature
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid
```
#### **2.1.2 Bắt đầu tạo khóa cho IMA**

```
sudo openssl req -new -nodes -utf8 -sha1 -days 36500 -batch \
               -x509 -config x509_evm.genkey \
               -outform DER -out x509_evm.der -keyout privkey_evm.pem
```

## **Bước 3: Chuẩn bị khóa EVM**

### **3.1 Nạp module kernel**

```
modprobe trusted
modprobe encrypted-keys
```

### **3.2 Nạp khóa cho kernel keyring**

```
keyctl session - sh -c '        
    mkdir -p /etc/keys

    # 1. Tạo dữ liệu ngẫu nhiên cho Master Key (KMK)
    dd if=/dev/urandom bs=1 count=32 > /etc/keys/kmk 2>/dev/null
    echo "Create KMK [OK]"

    # 2. Nạp KMK vào Session Keyring hiện tại (loại user)
    cat /etc/keys/kmk | keyctl padd user kmk @s
    echo "Load KMK into keyring [OK]"

    # 3. Tạo EVM Key trong keyring
    keyctl add encrypted evm-key "new user:kmk 64" @s
    echo "Create EVM key in RAM [OK]"

    # 4. Xuất EVM Key từ keyring ra file
    keyctl pipe $(keyctl search @s encrypted evm-key) > /etc/keys/evm-key
    echo "Export EVM to file [OK]"
'
```

## **Bước 4: Tích hợp vào quá trình khởi động (Initramfs)**

### **4.1 Tạo script cho initramfs**

```
sudo nano /etc/initramfs-tools/scripts/local-top/ima.sh
```
 ****


```
#!/bin/sh
PREREQ=""
prereqs()
{
    echo "$PREREQ"
}
case $1 in
prereqs)
    prereqs
    exit 0
    ;;
esac

# mount securityfs if not mounted
SECFS=/sys/kernel/security
grep -q  $SECFS /proc/mounts || mount -n -t securityfs securityfs $SECFS

# search for IMA trusted keyring, then for untrusted
ima_id="$(awk '/\.ima/ { printf "%d", "0x"$1; }' /proc/keys)"
if [ -z "$ima_id" ]; then
    ima_id=`keyctl search @u keyring _ima 2>/dev/null`
    if [ -z "$ima_id" ]; then
        ima_id=`keyctl newring _ima @u`
    fi
fi
# import IMA X509 certificate
evmctl import /etc/keys/x509_evm.der $ima_id

# search for EVM keyring
evm_id=`keyctl search @u keyring _evm 2>/dev/null`
if [ -z "$evm_id" ]; then
    evm_id=`keyctl newring _evm @u`
fi
# import EVM X509 certificate
evmctl import /etc/keys/x509_evm.der $evm_id

# a) import EVM encrypted key (User KMK approach)
cat /etc/keys/kmk | keyctl padd user kmk @u
keyctl add encrypted evm-key "load $(cat /etc/keys/evm-key)" @u

# enable EVM
echo "1" > /sys/kernel/security/evm
```

### **4.2 Cập nhật quyền thực thi và update dữ liệu cho initramfs**

```
sudo chmod +x /etc/initramfs-tools/scripts/local-top/ima.sh
sudo update-initramfs -u
```

# **Giai đoạn 2: Triển khai và kiểm thử**

## **1. Triển khai xác thực cho khi bắt đầu thực thi một file (định dạng binary)**

### **1.1 Ký xác thực cho file chương trình**

**Ký với chế độ bình thường, xác thực toàn bộ nội dung và toàn bộ các thuộc tính của file**
```
sudo evmctl sign --imasig --key /etc/keys/privkey_evm.pem 'your file'
```

**Cấu hình ký cho IMA không thay đổi, với EVM sẽ không ký xác thực cho các thuộc tính của hệ thống(UUID, Inode,...)**
```
sudo evmctl sign --imasig --portable --key /etc/keys/privkey_evm.pem 'your file'
```

**Kiểm tra nội dung đã được ký thành công hay chưa**
```
getfattr -m . -d 'your file'
```

```
Kết quả thành công khi kiểm tra

security.evm=0sBQIElDdd0ACAWmwhImAsByErBzJ9c9wQwqB7+bO5YYABMPvYYvjC2vk18Y+3GTkAwD/ogMdUyEKRQeNTqpiTvRrJUiuq8tlLxvlLOzPBwTjqgVZQ9JmLz9qotkk8JHTEugad2WqRY8KgJFdbarGuZe9NUsDPO1lAsRzkNNR1WvSABsh72zKVZ14=

security.ima=0sAwIElDdd0ACAdahE3aO88me53JiwdExKaooqt4p1BALWYIouP4lMvPKOaSuyKZ10s6wWO7JNlGUmARqgojoucoRUwbfWtXS+o9An4/05PB6y5Y7ktQmCZBR1VGNtSvjNOw/cnlYYC4gczmrcWOdAVj9HqLVjVujQz8K5m2vwkkBCXh+RG2TP3zM=
```
### **1.2 Kiểm tra các khóa đã được ký chính xác hay chưa**

**Kiểm tra chữ ký IMA**
```
sudo evmctl ima_verify --key /etc/keys/x509_evm.der 'your file'
```

**Kiểm tra chữ ký EVM**
```
sudo evmctl verify --key /etc/keys/x509_evm.der 'your file'
```
