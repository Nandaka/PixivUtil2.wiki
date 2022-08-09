Welcome to the PixivUtil2 wiki!

## Pixiv login using cookie
1. Extract the archive and add your username and password in `config.ini` at `[Authentication]` section.
   This is still required for Fanbox oAuth. If `config.ini` doesn't exists, just run the `PixivUtil2.exe` or `PixivUtil2.py` (if you run from source code) at least 1 time to auto-generate it.

   ![image](https://user-images.githubusercontent.com/836867/183622156-8092c2a1-8ec7-4aa7-9947-74f27e3a4064.png)


2. Open your browser (I'm using Chrome) and login to your pixiv account.
   After log in, it will automatically forward you to the main page. I'm using English language (It is accessible by clicking the down arrow next your profile pic in the main page).

   ![image](https://user-images.githubusercontent.com/836867/183611205-0c788442-18e2-4ca1-8af3-2e0019c3ee91.png)

3. Press `F12`, this will open a DevTools. Navigate to the `Network` tab and press `Ctrl+R` to reload the page from DevTools.
   This will reload the current page and record the traffic from pixiv. Copy the `user-agent` and update it in `config.ini` at `[Network]` section.

   ![image](https://user-images.githubusercontent.com/836867/183612765-94885d55-6aa7-4639-a1a4-873002ed2beb.png)
   ![image](https://user-images.githubusercontent.com/836867/183613065-3bb8f935-4d37-430c-b115-ada7d76475e1.png)

4. Navigate to `Application` tab and expand the `Cookies`. Select `https://www.pixiv.net` from the list.
   This will list all cookies from the pixiv server. Search for cookie named = `PHPSESSID`, then copy the value and paste it to the `cookie` in your `config.ini`. The value should be in `<member_id>_<random string>`, for example: `123456_AaBbccDDeeFFggHHIiJjkkllmMnnooPP`.
   Save your `config.ini`.
   
   ![image](https://user-images.githubusercontent.com/836867/183615311-b94c2700-2e3a-412d-aa77-b2c89765712e.png)
   ![image](https://user-images.githubusercontent.com/836867/183615553-d5536fba-474a-4827-a0f1-2faf11887b0b.png)

5. Check by running `PixivUtil2.exe` or `PixivUtil2.py` (if you run from source code).
   If the login successful, it will show the `member_id` (should the same as the cookie` and the Pixiv Premium status.
   You can also check by downloading age-restricted post.

   ![image](https://user-images.githubusercontent.com/836867/183616278-3afa58ee-b15a-4f84-a388-4d02ba105034.png)
   
   ![image](https://user-images.githubusercontent.com/836867/183617442-1bc4ab26-3c65-4b87-9dc2-d4e6936235e6.png)

## Fanbox login using cookie
1. Continue from above steps. This time open your browser (I'm using Chrome) and login to your Fanbox account.
   If you already logged in to your pixiv account, it will ask to continue to use your existing pixiv account.
   After successful login, it will forward you to the main page.
   Please note that I'm also using English as the language. It is changeable by clicking your profile pic and selecting the language (last item) in the drop down list.

2. Press `F12`, this will open a DevTools. I assume you are using the same browser to log in to your pixiv account, so we can skip to copy the user agent, else follow `Step #3` from above.

3. Navigate to `Application` tab and expand the `Cookies`. Select `https://www.fanbox.cc` from the list.
   This time search for cookie named `FANBOXSESSID`, and then copy the value, and paste it to `cookieFanbox` in your `config.ini`. It should follow the same format like your pixiv cookie (`<member_id>_<random string>`, for example: `123456_AaBbccDDeeFFggHHIiJjkkllmMnnooPP`).
   Save your `config.ini`.

   ![image](https://user-images.githubusercontent.com/836867/183619290-c9c15e99-21d6-4a05-bf0d-c05ff3444bc7.png)

5. Check by running `PixivUtil2.exe` or `PixivUtil2.py` (if you run from source code).
   You can check it by downloading a post that accessible from your account.
   Please note that this application doesn't give free access to all the contents. You still need to be subscribed to the author to be able to download their premium contents.
   
   ![image](https://user-images.githubusercontent.com/836867/183620412-3f37b2de-9da6-4154-bde5-297e03d96fd0.png)


## [WhiteCube Related](https://github.com/Nandaka/PixivUtil2/wiki/WhiteCube-related)

## Useful Tips
1. Handling username changes
   
   [whinette](https://github.com/whinette) already created a script to handle this (https://github.com/whinette/pixixDownloader_cleaning, Refer to [Issue #169](https://github.com/Nandaka/PixivUtil2/issues/169#issuecomment-269805487)).

2. Running in Windows Environment
   
   There are 2 Option available:
   1. Download the executable version from the [releases page](https://github.com/Nandaka/PixivUtil2/releases).
   2. Run from source code: see [IDE-Enviroment-(Windows)](https://github.com/Nandaka/PixivUtil2/wiki/IDE-Enviroment-(Windows))
3. Running in Linux Environment

   I'm developing the script in Windows environment, so I'm not sure if there is something broken for linux. By right it should be working as long the required libraries are installed (Refer to [Issue #176](https://github.com/Nandaka/PixivUtil2/issues/176)).