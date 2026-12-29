# Kho file cai

Kho nay chi giu file cai va ban ke de lay file cai va cap nhat tu dong. Khong giu source. Khong giu khoa.

## Cau truc

- `catalog.json` — danh sach du an
- `apps/{du-an}/app.json` — ten du an va he dieu hanh
- `apps/{du-an}/latest.json` — ban dang phat, dung de cap nhat tu dong
- `apps/{du-an}/{he-dieu-hanh}/{ban}/` — file cai cua dung ban do

He dieu hanh: `android-phone`, `android-tablet`, `android-tv`, `android-box`, `android-universal`, `windows`, `macos`, `ios`, `ipados`.

Du an moi them thu muc `apps/{id}`. Ban moi them thu muc so ban. Khong de file cai lung tung o goc kho.

File goc chi giu khi mot link cu da phat hanh va khong doi duoc. File do la ban dang phat, khong phai cho luu moi ban.

## Du an trong kho

- `child` — Child. Ban dang phat: `apps/child/latest.json`

## Child

Ma Downloader tivi `7905620` van tai file goc:

https://raw.githubusercontent.com/dhn36-official/3-Child/main/Child-tv.apk

File goc `Child.apk`, `Child-phone.apk`, `Child-tablet.apk`, `Child-tv.apk`, `Child-box.apk`, `Child-pc.apk`, `Child-universal.apk` la ban Child dang phat. Ban khac nam trong `apps/child/`.

Ban thap hon ban dang phat van duoc luu theo so ban, nhung khong thay file goc, de may da cai ban cao hon khong bi ha ban.

Cap nhat tu dong doc `apps/child/latest.json`.

