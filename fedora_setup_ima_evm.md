# **Chuẩn bị khóa bảo mật cho hệ thống**

## **Chuẩn bị khóa cho module IMA và EVM**

```
sudo nano x509_evm.genkey
```

```
[ req ]
default_bits = 2048   
distinguished_name = req_distinguished_name
prompt = no
string_mask = utf8only
x509_extensions = myexts

[ req_distinguished_name ]
O = FedoraSecurity
CN = IMA Signing Key
emailAddress = admin@localhost

[ myexts ]
basicConstraints=critical,CA:FALSE
keyUsage=digitalSignature
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid
```

```
sudo openssl req -new -nodes -utf8 -sha256 -days 36500 -batch \
               -x509 -config x509_evm.genkey \
               -outform DER -out x509_evm.der -keyout privkey_evm.pem
```

```
# Nạp module trước khi tạo
sudo modprobe trusted
sudo modprobe encrypted_keys
```

```
sudo -i
mkdir -p /etc/keys

# 1. Tạo Master Key (KMK)
dd if=/dev/urandom bs=1 count=32 > /etc/keys/kmk 2>/dev/null

# 2. Nạp KMK vào Session keyring để dùng tạm
cat /etc/keys/kmk | keyctl padd user kmk @s

# 3. Tạo EVM Key (được mã hóa bởi KMK)
keyctl add encrypted evm-key "new user:kmk 64" @s

# 4. Lưu EVM Key ra file
keyctl pipe $(keyctl search @s encrypted evm-key) > /etc/keys/evm-key

exit
```
### **Tạo Dracut Module tùy chỉnh**

```
sudo mkdir -p /usr/lib/dracut/modules.d/98ima-custom
```

```
#!/bin/bash

check() {
    return 0
}

depends() {
    return 0
}

install() {
    # 1. Copy các lệnh cần thiết
    inst_multiple evmctl keyctl awk grep mount cat mkdir

    # 2. Copy thư mục keys và các file khóa
    inst_dir /etc/keys
    if [ -f /etc/keys/x509_evm.der ]; then inst /etc/keys/x509_evm.der; fi
    if [ -f /etc/keys/kmk ]; then inst /etc/keys/kmk; fi
    if [ -f /etc/keys/evm-key ]; then inst /etc/keys/evm-key; fi

    # 3. Đăng ký script chạy lúc boot (hook pre-pivot)
    inst_hook pre-pivot 50 "$moddir/ima-keys-load.sh"
}
```

### **Tạo script thực thi lúc boot (`ima-keys-load.sh`)**

**Chứa logic nạp khóa tại lúc boot**
```
sudo nano /usr/lib/dracut/modules.d/98ima-custom/ima-keys-load.**sh**
```

```
#!/bin/sh
# Load thư viện dracut để dùng hàm info/warn
. /lib/dracut-lib.sh

info "FEDORA-IMA: Starting Key Loading..."

# 1. Mount securityfs
SECFS=/sys/kernel/security
if ! grep -q "$SECFS" /proc/mounts; then
    mkdir -p "$SECFS"
    mount -n -t securityfs securityfs "$SECFS"
fi

# 2. Setup Keyring
# Trên Dracut, script chạy quyền root, keyring user của root là @u
ima_id=$(keyctl search @u keyring _ima 2>/dev/null)
if [ -z "$ima_id" ]; then
    ima_id=$(keyctl newring _ima @u)
fi

evm_id=$(keyctl search @u keyring _evm 2>/dev/null)
if [ -z "$evm_id" ]; then
    evm_id=$(keyctl newring _evm @u)
fi

# 3. Import IMA/EVM Public Keys
if [ -f "/etc/keys/x509_evm.der" ]; then
    evmctl import /etc/keys/x509_evm.der "$ima_id"
    evmctl import /etc/keys/x509_evm.der "$evm_id"
    info "Imported X509 keys."
else
    warn "Missing /etc/keys/x509_evm.der"
fi

# 4. Import EVM Encrypted Key
if [ -f "/etc/keys/kmk" ] && [ -f "/etc/keys/evm-key" ]; then
    cat /etc/keys/kmk | keyctl padd user kmk @u
    keyctl add encrypted evm-key "load $(cat /etc/keys/evm-key)" @u
    info "Imported EVM encrypted key."
else
    warn "Missing kmk or evm-key"
fi

# 5. Enable EVM
if [ -e "$SECFS/evm" ]; then
    echo "1" > "$SECFS/evm"
    info "EVM Enabled."
fi
```


```
echo 'add_drivers+=" encrypted_keys trusted "' | sudo tee /etc/dracut.conf.d/ima.conf
```

**Build lại init RAM**
```
sudo dracut -f -v
```
