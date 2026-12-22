# Rust Surveys

Ask people a few questions by link and see the results: ratings, choices and written answers. One small Rust program with a web dashboard and sign-in.

![Survey results with bars](/docs/surveys.jpg)

## What it does

- Asks five kinds of questions: rating, "would you recommend us", choose one, choose any, and written answers.
- Gives each survey its own link. People answer on a phone or computer without signing in.
- Shows the average, the recommendation score, a bar for each choice, and what people wrote.
- Keeps the questions fixed once people have answered, so results stay comparable. Copy a survey to change it.
- Lets you read or delete single answers, and exports everything as a spreadsheet.

It is inspired by Formbricks and written from scratch.

Set `site` under `[server]` in `client.toml` to the public address, so the link you copy is the right one.

## Know the limits

- The same person can answer more than once. Don't use it for votes that matter.
- It doesn't pop up inside a website or app. Share the link, or put it behind a QR code.
- Every question is shown to everyone. There are no questions that depend on earlier answers.
- It doesn't send a message when an answer comes in.
- A survey holds up to 20,000 answers.
- If you ask for names or health details, the usual privacy rules apply to you.

## Run it on Windows

You need [Rust](https://rustup.rs) and nothing else. The first build downloads the right toolchain and takes a few minutes.

```powershell
cargo run --release
```

Open <http://127.0.0.1:8080> and create the admin account.

## Run it on Linux

The Linux build has not been tested yet. It needs a C compiler, `pkg-config` and the OpenSSL headers.

```sh
RUSTUP_TOOLCHAIN=stable cargo run --release
```

## Set it up for a client

1. Copy this repository.
2. Edit `client.toml`: name, colours, time zone, and which apps are on.
3. Replace `branding/logo.svg`.
4. Start it and create the admin account **before** the site is reachable from the internet. Until then, the first visitor could create it.
5. Put it behind a web server that provides HTTPS, pass on the original `Host` header, and set `secure_cookies = true`.

Back up the `data` folder while the program is stopped. It holds everything.

## Test it

```powershell
cargo test
```

The tests start the real server on a free port and use it like a browser would.

## More apps

This project is made from [rust-client-starter](https://github.com/txrunx/rust-client-starter), which has all apps together in one dashboard.
