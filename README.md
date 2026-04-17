# Voice Bot

A simple browser voice bot built with Express, Socket.IO, and the Web Speech API.

The browser records speech, sends the text to the server, receives a reply, and speaks the reply back.

## Requirements

- Node.js
- npm
- A browser that supports the Web Speech API, such as Chrome

## Setup

```bash
npm install
```

## Run

For development:

```bash
npm run dev
```

For normal start:

```bash
npm start
```

Then open:

```text
http://localhost:3000
```

You can set a custom port with the `PORT` environment variable.

## Project Structure

```text
index.js              Express and Socket.IO server
views/index.html      Main page
public/js/script.js   Browser speech and Socket.IO client code
public/css/style.css  Page styles
```

## Notes

The bot reply is currently a placeholder in `getBotReply()` inside `index.js`.
