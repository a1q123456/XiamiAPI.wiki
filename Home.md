# APIs
## IXiamiAPI
```C++
        virtual HRESULT XiamiLogin(
                const char *email,                     // [in] email
                const char *password,                  // [in] password
                IXiamiUserInfo **out,                  // [out] user info
                const char *validation = ""            // [in] validation code
        ) = 0;

        virtual HRESULT GetCaptcha(
                IStr ** out                             // [out] png format captcha data
        ) = 0;

        virtual HRESULT GetArtistHotSong(
                const int artist_id,                    // [in] artist id
                IGenericArray ** out                    // [out] array of song info, type `IXiamiSongInfo`
        ) = 0;

        virtual HRESULT GetPlaylist(const int id,       // [in] playlist id
                const int type,                         // [in] playlist type,
                IGenericArray ** out                // [out] array of song, type `IXiamiPlaylistInfo`
        ) = 0;

        virtual HRESULT GetUserRecommendPlaylist(
                IGenericArray ** out                // [out] array of playlist, type `IXiamiPlaylistInfo`
        ) = 0;

        virtual HRESULT GetRecommendPlaylist(
                IGenericArray ** out                // [out] array of playlist, type `IXiamiPlaylistInfo`
        ) = 0;

        virtual HRESULT GetCollectionPlaylist(
                const int collection_id,            // [in] collection id
                IGenericArray ** out                // [out] array of playlist, type `IXiamiPlaylistInfo`
        ) = 0;

        virtual HRESULT GetAlbumPlaylist(
                const int album_id,                 // [in] album id
                IGenericArray ** out                // [out] array of playlist, type `IXiamiPlaylistInfo`
        ) = 0;

        virtual HRESULT GetSongPlaylist(
                const int song_id,                  // [in] song id
                IGenericArray ** out                // [out] array of playlist, type `IXiamiPlaylistInfo`
        ) = 0;

        virtual HRESULT CaserDecode(
                const char *val,                    // [in] original string
                IStr ** out                         // [out] decode result
        ) = 0;

        virtual HRESULT GetRecommendCollection(
                IGenericArray ** out                // [out] array of collection info, type `IXiamiCollectionInfo`
        ) = 0;

        virtual HRESULT DecLocation(
                const char *location,               // [in] original location
                IStr ** out                         // [out] real location
        ) = 0;

        virtual HRESULT Search(
                const char *key,                    // [in] search key utf8 encoded
                IGenericArray ** out,               // [out] array of song info, type `IXiamiSongInfo`
                const int page = 1,                 // [in] page number
                const int limit = 25               // [in] count of search result per page

        ) = 0;

        virtual HRESULT GetSong(
                const char *song_id,                // [in] song id
                IXiamiSongInfo ** out                // [out] song info
        ) = 0;

        virtual HRESULT GetArtistHotList(
                const int artist_class,             // [in] artist class
                const int artist_type,              // [in] artist type
                IGenericArray ** out                // [out] array of artist info, type `IXiamiArtistInfo`
        ) = 0;

        virtual HRESULT GetArtistCategory(
                IGenericArray ** out                // [out] array of category info, type `IXiamiArtistCategoryInfo`
        ) = 0;

        virtual HRESULT GetHotSearchKey(
                IGenericArray ** out                // [out] array of search key info, type `IXiamiHotSearchKeyInfo`
        ) = 0;

        virtual HRESULT GetRankList(
                IGenericArray ** out                // [out] array of rank info, type `IXiamiRankInfo`
        ) = 0;

        virtual HRESULT GetFileContentFromUrl(
                const char *url,                   // [in] file url
                IStr **out                         // [out] file content
        ) = 0;
        virtual void Release() = 0; // release object
```

# Data structure
## IGenericArray
```C++
        virtual IUnknown * get_element(unsigned long index) = 0; // use dynamic_cast to cast to real type
        virtual unsigned long length() = 0; // get object count
        virtual void Release() = 0; // release object
```
## IStr
```C++
        virtual const char * c_str() = 0; // get c style string
        virtual unsigned long length() = 0; // get str length
        virtual void Release() = 0; // release object
```