### Ubuntu <a name="Ubuntu" />

    $ sudo add-apt-repository -y ppa:emoraes25/cid
    $ sudo apt update && sudo apt -y install cid cid-gtk

### Debian <a name="Debian" />

    $ keys_dir='/etc/apt/keyrings' ; repos_dir="${keys_dir%/*}/sources.list.d"
    $ [ -d "$keys_dir" ] || sudo mkdir -m0755 -p "$keys_dir"
    $ wget -qO - https://cid-doc.github.io/keys/CID-GPG-KEY | sudo gpg --dearmor -o "${keys_dir}/cid-archive-keyring.pgp"
    $ sudo wget -qO "${repos_dir}/cid.sources" https://cid-doc.github.io/docs/cid.sources
    $ sudo apt update && sudo apt -y install cid cid-gtk

### Fedora <a name="Fedora" />

    $ sudo rpm --import https://cid-doc.github.io/keys/CID-GPG-KEY
    $ sudo dnf config-manager addrepo --from-repofile=https://cid-doc.github.io/docs/cid.repo
    $ sudo dnf install cid

### OpenSUSE <a name="OpenSUSE" />

    $ sudo rpm --import https://cid-doc.github.io/keys/CID-GPG-KEY
    $ sudo zypper ar https://cid-doc.github.io/docs/cid.repo
    $ sudo zypper in cid

### Other distros <a name="Other" />
After installing the [requirements](#Requirements), download the tarball, unzip it and run as **root** the **INSTALL.sh** script. You can use the following commands:

    $ ver='x.x.x' #current version
    $ wget https://downloads.sf.net/c-i-d/files/cid-${ver}.tar.gz    
    $ tar -xzf cid-${ver}.tar.gz
    $ cd cid-${ver}
    $ sudo ./INSTALL.sh

>**Note:** Run `sudo ./INSTALL.sh uninstall` to uninstall the program files from the same version of the package.