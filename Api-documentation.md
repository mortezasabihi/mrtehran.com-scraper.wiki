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
            "title": "Zaman",
            "artist": "Saeid Poursaeid",
            "files": [
                {
                    "url": "https://cdnmrtehran.ir/media/mp3s_64/saeid_poursaeid/saeid_poursaeid_zaman.mp3",
                    "quality": "64"
                },
                {
                    "url": "https://cdnmrtehran.ir/media/mp3s_128/saeid_poursaeid/saeid_poursaeid_zaman.mp3",
                    "quality": "128"
                },
                {
                    "url": "https://cdnmrtehran.ir/media/mp3s/saeid_poursaeid/saeid_poursaeid_zaman.mp3",
                    "quality": "320"
                }
            ],
            "cover": "https://cdnmrtehran.ir/media/mp3s/saeid_poursaeid/saeid_poursaeid_zaman.jpg",
            "url": "https://mrtehran.com/mp3/49554/saeid-poursaeid/zaman"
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
        "files": [
            {
                "url": "https://cdnmrtehran.ir/media/mp3s_64/saeid_poursaeid/saeid_poursaeid_zaman.mp3",
                "quality": "64"
            },
            {
                "url": "https://cdnmrtehran.ir/media/mp3s_128/saeid_poursaeid/saeid_poursaeid_zaman.mp3",
                "quality": "128"
            },
            {
                "url": "https://cdnmrtehran.ir/media/mp3s/saeid_poursaeid/saeid_poursaeid_zaman.mp3",
                "quality": "320"
            }
        ],
        "cover": "https://cdnmrtehran.ir/media/mp3s/saeid_poursaeid/saeid_poursaeid_zaman.jpg",
        "url": "https://mrtehran.com/mp3/49554/saeid-poursaeid/zaman"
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
            "id": "57",
            "name": "Shadmehr Aghili",
            "link": "https://mrtehran.com/artist/57",
            "thumb": "https://cdnmrtehran.ir/media/artists/5dcdc3011ae8e.jpg"
        },
    ]
}
```

# Get single artist

**URL** : `/artists/5`

**Method** : `GET`

**Params** : 
- `id[integer]` : required

**Data example**

```json
{
    "status": 200,
    "data": {
        "name": "Xaniar Khosravi",
        "social": [
            {
                "title": "instagram",
                "url": "https://instagram.com/xaniarkhosravi"
            },
            {
                "title": "telegram",
                "url": "https://telegram.me/xaniarkhosravimusic"
            }
        ],
        "cover": "https://cdnmrtehran.ir/media/artists/5bf28638c74b2.jpg"
    }
}
```

# Get artist musics

**URL** : `/artists/57/musics`

**Method** : `GET`

**Params** : 
- `id[integer]` : required

**Data example**

```json
{
    "status": 200,
    "data": [
        {
            "title": "Bi Ehsas",
            "artist": "Shadmehr Aghili",
            "files": [
                {
                    "url": "https://cdnmrtehran.ir/media/mp3s_64/shadmehr_aghili/shadmehr_aghili_bi_ehsas.mp3",
                    "quality": "64"
                },
                {
                    "url": "https://cdnmrtehran.ir/media/mp3s_128/shadmehr_aghili/shadmehr_aghili_bi_ehsas.mp3",
                    "quality": "128"
                },
                {
                    "url": "https://cdnmrtehran.ir/media/mp3s/shadmehr_aghili/shadmehr_aghili_bi_ehsas.mp3",
                    "quality": "320"
                }
            ],
            "cover": "https://cdnmrtehran.ir/media/mp3s/shadmehr_aghili/shadmehr_aghili_bi_ehsas.jpg",
            "url": "https://mrtehran.com/mp3/47830/shadmehr-aghili/bi-ehsas"
        },
    ]
}
```

# Get artist albums

**URL** : `/artists/57/albums`

**Method** : `GET`

**Params** : 
- `id[integer]` : required

**Data example**

```json
{
    "status": 200,
    "data": [
        {
            "title": "Tasvir",
            "url": "https://mrtehran.com/mp3/42320/shadmehr-aghili/eteraf",
            "cover": "https://cdnmrtehran.ir/media/mp3s/Shadmehr_Aghili/Albums/tasvir/tasvir_thumb.jpg"
        },
    ]
}
```