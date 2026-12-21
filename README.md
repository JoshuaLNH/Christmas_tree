# 🎄 Gifting Tree

Hi, I'm Joshua! This is my Christmas website, made for Hack Club.

It's a snowy scene with a tree, a capybara and a cat. You can leave me a message by hanging a gift on it, and you can click any gift to read what someone wrote.

## How to use it

1. Press **leave me a gift!**
2. Tap the spot where you want your gift to hang.
3. Pick a gift, write your name and your message (200 characters max), and send it.

Your gift shows up right away for everyone. The counter at the top shows how many gifts are on the tree.

## Made with

HTML, CSS, JavaScript and Firebase Realtime Database. No framework.

## Files

- `index.html`: the page, the forms and the pop-ups
- `style.css`: the look and the falling snow
- `script.js`: the code that saves and shows the gifts
- `Images/`: all the pixel art

## Run it

Open `index.html` in your browser. If the images don't load, start a small server instead:

```bash
python3 -m http.server 8000
```

Then go to `http://localhost:8000`.

## Use your own Firebase

1. Create a project on [Firebase](https://console.firebase.google.com) and add a web app.
2. Create a Realtime Database.
3. Put your own config at the top of `script.js`.
4. Set the rules so people can read and add gifts, but not edit or delete them. You can only delete a message yourself, from the Firebase console.

## Add a new gift

1. Put the image in `Images/` and name it `gift_5.png` (or the next number).
2. Add one line to the picker in `index.html`:

```html
<label><input type="radio" name="gift" value="Images/gift_5.png"><img src="Images/gift_5.png" alt="Gift 5"></label>
```

3. Allow the new picture in your Firebase rules, or the gift will be refused.

Merry Christmas! 🎁
