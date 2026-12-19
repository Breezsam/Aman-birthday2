HOW TO PUBLISH ON GITHUB PAGES (about 5 minutes)

1. Open index.html in any text editor. At the top of the script, change:
     name: "Bhai"  ->  his real name
     age: null     ->  his age, or leave null
   You can also edit the letter text there.

2. ADD THE SONG (important):
   Put your Bollywood birthday song in this folder and name it exactly:  song.mp3
   Good picks: "Baar Baar Din Yeh Aaye" or "Aaj Ki Party".
   Keep the file under 25 MB (a 3 to 4 minute mp3 is about 4 MB).
   If song.mp3 is missing, the site plays a simple Happy Birthday tune instead.

3. Go to github.com -> New repository -> name it e.g. "birthday" -> Public -> Create.
4. Click "uploading an existing file", drag in index.html, song.mp3 and the images folder -> Commit.
5. Settings -> Pages -> Source: "Deploy from a branch" -> Branch: main, folder: / (root) -> Save.
6. After about a minute your link is ready: https://YOUR-USERNAME.github.io/birthday/
   Send that link to your brother.

NOTE ON AUTOPLAY: phones and browsers never allow sound without a tap, so the site opens with a
"Enter" button. That one tap starts the music and the whole show.
