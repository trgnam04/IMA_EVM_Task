# Tạo cấu trúc thư mục gói

```
mkdir -p mypackage_1.0_arm64/DEBIAN
mkdir -p mypackage_1.0_arm64/usr/local/bin
```

# Tạo file chương trình cơ bản

```
cat <<EOF > mypackage_1.0_arm64/usr/local/bin/secure_app.py
#!/usr/bin/python3
print("Hello! I am a signed script running securely.")
EOF
```

# Cấp quyền thực thi cơ bản

```
chmod 755 mypackage_1.0_arm64/usr/local/bin/secure_app.py
```
**Sau đó thực hiện ký gửi với cờ --portable để bỏ qua các attr của hệ thống**


# Trích xuất các file signature của file chương trình
**Trích xuất file signature của chữ ký ima**

```
getfattr -n security.ima --only-values secure_app.py | xxd -p | tr -d '\n' > secure_app.py.sig
```

**Trích xuất file signature của chữ ký evm**

```
getfattr -n security.evm --only-values secure_app.py | xxd -p | tr -d '\n' > secure_app.py.sig
```

# Chuẩn bị script posinst để nạp lại khóa trong lúc install package

```
#!/bin/sh
set -e

TARGET_FILE="/usr/local/bin/secure_app.py"
IMA_SIG_FILE="/usr/local/bin/secure_app.py.ima.sig"
EVM_SIG_FILE="/usr/local/bin/secure_app.py.evm.sig"

if [ "$1" = "configure" ]; then
    echo "Configuring Secure App..."

    # 1. Chuẩn hóa Metadata
    chown root:root "$TARGET_FILE"
    chmod 755 "$TARGET_FILE"

    # 2. Nạp IMA
    if [ -f "$IMA_SIG_FILE" ]; then
        # Đọc hex thuần
        RAW_HEX=$(cat "$IMA_SIG_FILE" | tr -d '[:space:]')        
        IMA_VAL="0x$RAW_HEX"
        
        setfattr -n security.ima -v "$IMA_VAL" "$TARGET_FILE"
        echo "Applied IMA signature (Length: ${#RAW_HEX} chars)."
        rm -f "$IMA_SIG_FILE"
    fi

    # 3. Nạp EVM
    if [ -f "$EVM_SIG_FILE" ]; then
        RAW_HEX=$(cat "$EVM_SIG_FILE" | tr -d '[:space:]')        
        EVM_VAL="0x$RAW_HEX"
        
        setfattr -n security.evm -v "$EVM_VAL" "$TARGET_FILE"
        echo "Applied EVM signature (Length: ${#RAW_HEX} chars)."
        rm -f "$EVM_SIG_FILE"
    fi
fi
exit 0
```

**Cấp quyền thực thi cho script**
```
chmod 755 mypackage_1.0-1_amd64/DEBIAN/postinst
```

# Thực hiện build package
```
dpkg-deb --build mypackage_1.0-1_amd64
```

# Thực hiện install package
```
sudo dpkg -i 'your file name'.deb
```