# **Tạo và trích xuất khóa cho file phần mềm**
Thực hiện tương tự trên ubuntu

# **Đóng gói thư mục phần mềm**
```
mkdir -p helloworld-1.0
cp app_script.sh app_script.sh.ima.sig app_script.sh.evm.sig helloworld-1.0/

# Nén lại và đưa vào thư mục SOURCES của rpmbuild
tar -czvf ~/rpmbuild/SOURCES/helloworld-1.0.tar.gz helloworld-1.0/
```
# **Cài đặt công cụ cần thiết**

```
sudo dnf install rpm-build rpmdevtools ima-evm-utils attr vim-common
```
# **Thiết lập môi trường RPM**

```
rpmdev-setuptree
```
# **Tạo thư mục làm việc và Script**

```
mkdir -p ~/build_temp
cd ~/build_temp

echo -e '#!/bin/bash\necho "Hello World from Signed RPM!"' > app_script.sh
chmod 755 app_script.sh
```

# **Đóng gói source thành tarball**

# **Tạo file cấu hình gói RPM**

Tạo file `helloworld.spec` trong thư mục `~/rpmbuild/SPECS/`
```
nano ~/rpmbuild/SPECS/helloworld.spec
```

```
Name:           helloworld
Version:        1.0
Release:        1%{?dist}
Summary:        App Script with IMA/EVM Signatures
License:        GPL
Source0:        %{name}-%{version}.tar.gz
BuildArch:      noarch
Requires:       attr

%description
Installed package for secure script on IMA and EVM

%prep
%setup -q

%install
rm -rf %{buildroot}
mkdir -p %{buildroot}/usr/local/bin

# Copy script và các file chữ ký vào gói
install -m 755 app_script.sh %{buildroot}/usr/local/bin/app_script.sh
install -m 644 app_script.sh.ima.sig %{buildroot}/usr/local/bin/app_script.sh.ima.sig
install -m 644 app_script.sh.evm.sig %{buildroot}/usr/local/bin/app_script.sh.evm.sig

%files
/usr/local/bin/app_script.sh
/usr/local/bin/app_script.sh.ima.sig
/usr/local/bin/app_script.sh.evm.sig

%post
TARGET="/usr/local/bin/app_script.sh"
IMA_SIG="/usr/local/bin/app_script.sh.ima.sig"
EVM_SIG="/usr/local/bin/app_script.sh.evm.sig"

echo "Setting up IMA/EVM signatures..."

chown root:root "$TARGET"
chmod 755 "$TARGET"

# Nạp IMA
if [ -f "$IMA_SIG" ]; then
    # Đọc hex thuần (xxd output)
    RAW_HEX=$(cat "$IMA_SIG" | tr -d '[:space:]')
    # Thêm tiền tố 0x
    setfattr -n security.ima -v "0x$RAW_HEX" "$TARGET"
    rm -f "$IMA_SIG"
    echo " -> Applied IMA signature."
fi

# Nạp EVM
if [ -f "$EVM_SIG" ]; then
    RAW_HEX=$(cat "$EVM_SIG" | tr -d '[:space:]')
    setfattr -n security.evm -v "0x$RAW_HEX" "$TARGET"
    rm -f "$EVM_SIG"
    echo " -> Applied EVM signature."
fi

%changelog
* Wed Dec 10 2025 Developer <dev@example.com> - 1.0-1
- Initial build
```
# **Build gói RPM**

```
rpmbuild -ba ~/rpmbuild/SPECS/helloworld.spec
```

**Cài đặt gói phần mềm**
```
sudo rpm -ivh ~/rpmbuild/RPMS/noarch/helloworld-1.0-1.*.noarch.rpm
```