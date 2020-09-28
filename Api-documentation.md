### Base Url : https://mrtehran-scraper.herokuapp.com 

# Get all musics

**URL** : `/musics/all?page=1`

**Method** : `GET`

**Url Params** : 
- `page[integer]` : optional

**Data example**

```json
{
    "status": 200,
    "data": [
        {
            "title": "Banooye Bad",
            "artist": "Azad Kamalian",
            "url": "https://mrtehran.com/mp3/53570/azad-kamalian/banooye-bad",
            "file": "https://cdnmrtehran.ir/media/mp3s/azad_kamalian/azad_kamalian_banooye_bad.mp3",
            "cover": "https://cdnmrtehran.ir/media/mp3s/azad_kamalian/azad_kamalian_banooye_bad_thumb.jpg"
        },
        {
            "title": "Refigh",
            "artist": "Shahab Ramezan",
            "url": "https://mrtehran.com/mp3/53569/shahab-ramezan/refigh",
            "file": "https://cdnmrtehran.ir/media/mp3s/shahab_ramezan/shahab_ramezan_refigh.mp3",
            "cover": "https://cdnmrtehran.ir/media/mp3s/shahab_ramezan/shahab_ramezan_refigh_thumb.jpg"
        },
    ]
}
```

# Get single music

**URL** : `/musics/get?url=https://mrtehran.com/mp3/49554/saeid-poursaeid/zaman`

**Method** : `GET`

**Url Params** : 
- `url[string]` : required

**Data example**

```json
{
    "status": 200,
    "data": {
        "title": "Zaman",
        "artist": "Saeid Poursaeid",
        "file": "https://cdnmrtehran.ir/media/mp3s/saeid_poursaeid/saeid_poursaeid_zaman.mp3",
        "cover": "https://cdnmrtehran.ir/media/mp3s/saeid_poursaeid/saeid_poursaeid_zaman.jpg"
    }
}
```

# Get all artists

**URL** : `/artists/all?page=1`

**Method** : `GET`

**Url Params** : 
- `page[integer]` : optional

**Data example**

```json
{
    "status": 200,
    "data": [
        {
            "id": "100",
            "name": "Masih & Arash",
            "url": "https://mrtehran.com/artist/100",
            "cover": "https://cdnmrtehran.ir/media/artists/5f1d88b131ec5.jpg"
        },
        {
            "id": "455",
            "name": "Mohsen Ebrahimzadeh",
            "url": "https://mrtehran.com/artist/455",
            "cover": "https://cdnmrtehran.ir/media/artists/5bbb72177e372.jpg"
        },
    ]
}
```

# Get single artist

**URL** : `/artists/69`

**Method** : `GET`

**Params** : 
- `id[integer]` : required

**Data example**

```json
{
    "status": 200,
    "data": {
        "name": "Ali Abdolmaleki",
        "cover": "https://cdnmrtehran.ir/media/artists/5bf827310be5b.jpg",
        "bio": "علی عبدالمالکی\nعلی عبدالمالکی متولد ۲۶ مرداد سال ۱۳۶۳ صادره از تهران\nاصلیت تویسرکانی دارد و بزرگ شده محله مشیریه تهران است\nدر کودکی پدر خود را از دست داده و تنها یار همیشگی وی مادر عزیزش هست که همیشه موفقیتش را مدیون دعای مادرش میداند\nدر سالهای اخیر توانست سازهای کیبورد و گیتار را بصورت حرفه ای فرا گیرد\nاولین آلبوم وی ( خدا نشناس ) با تنظیم دی جی سروش اس جی ترک ( سید سروش طباطبایی ) با تمام مشکلات و سختی ها روانه بازار شد و شروع فعالیت حرفه ای این دو بود\nپس از چندی آلبوم دوم خود را مجدد با تنظیم سروش طباطبایی به نام ( نا مسلمون ) عرضه کرد\nسومین آلبوم ( که بصورت مجاز روانه بازار خواهد شد ) پس از سکوتی چند ساله بلاخره بزودی منتشر می شود\nاین سکوت نوید آلبومی کم نظیر را میدهد . در این آلبوم بزرگان موسیقی ایران زمین فعالیت دارند\n"
    }
}
```

# Get artist musics

**URL** : `/artists/69/musics`

**Method** : `GET`

**Params** : 
- `id[integer]` : required

**Data example**

```json
{
    "status": 200,
    "data": [
        {
            "title": "Khosh Behalet (Live Version)",
            "artist": "Ali Abdolmaleki",
            "file": "https://cdnmrtehran.ir/media/mp3s/ali_abdolmaleki/ali_abdolmaleki_khosh_behalet_live_version.mp3",
            "cover": "https://cdnmrtehran.ir/media/mp3s/ali_abdolmaleki/ali_abdolmaleki_khosh_behalet_live_version.jpg"
        },
        {
            "title": "Eteraf",
            "artist": "Ali Abdolmaleki",
            "file": "https://cdnmrtehran.ir/media/mp3s/ali_abdolmaleki/ali_abdolmaleki_eteraf.mp3",
            "cover": "https://cdnmrtehran.ir/media/mp3s/ali_abdolmaleki/ali_abdolmaleki_eteraf.jpg"
        },
    ]
}
```

# Get artist albums

**URL** : `/artists/69/albums`

**Method** : `GET`

**Params** : 
- `id[integer]` : required

**Data example**

```json
{
    "status": 200,
    "data": [
        {
            "title": "Khoda Nashnas",
            "url": "https://mrtehran.com/mp3/39770/ali-abdolmaleki/cheshmaye-man",
            "cover": "https://cdnmrtehran.ir/media/mp3s/Ali_Abdolmaleki/Albums/Khoda_Nashnas/khoda_nashnas_thumb.jpg"
        },
        {
            "title": "Na Mosalmoon",
            "url": "https://mrtehran.com/mp3/39778/ali-abdolmaleki/roo-ki-ghasam-mikhordi",
            "cover": "https://cdnmrtehran.ir/media/mp3s/Ali_Abdolmaleki/Albums/Na_Mosalmoon/na_mosalmoon_thumb.jpg"
        }
    ]
}
```