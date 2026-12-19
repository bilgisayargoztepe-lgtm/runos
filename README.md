# RunOS

izgeRUN cihazlarının kişisel bulut işletim sistemi. 64 bit x86 bir bilgisayara ya da mini PC'ye de kurulabilir.

**[Son sürümü indir (ISO)](https://github.com/bilgisayargoztepe-lgtm/runos/releases/latest/download/runos-x86_64.iso)** · [Bütün sürümler](https://github.com/bilgisayargoztepe-lgtm/runos/releases)

## Kurulum

1. ISO'yu Rufus ile USB belleğe yazın. Sorarsa DD modunu seçin.
2. BIOS'ta UEFI açık, Secure Boot kapalı olsun.
3. Bilgisayarı USB bellekten başlatıp "RunOS'u diske kur"u seçin. **Seçtiğiniz diskteki her şey silinir.**
4. Tarayıcıda `http://runos.local` adresini ya da ekranda yazan adresi açın.

Ayrıntılar ve destek: https://izgerun.com/runos/#kendin-kur

Bu depoda yalnızca kurulum dosyaları yayınlanır.

## Açık kaynak yazılımlar

RunOS, GPL ve başka açık kaynak lisanslarıyla dağıtılan yazılımlar içerir; bunların arasında Linux çekirdeği, BusyBox, GRUB, Samba, btrfs-progs ve FFmpeg vardır. Her yazılım kendi lisansına tabidir.

- Sistem paketleri Alpine Linux 3.25 depolarından değiştirilmeden alınır. Kaynakları ve derleme tarifleri: https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.25-stable
- Açılış yükleyicisi GRUB, Ubuntu 24.04'ün paketinden gelir. Kaynağı: https://packages.ubuntu.com/source/noble/grub2
