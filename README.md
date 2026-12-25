# npwd_qbx_mail

A mail app for the [npwd](https://github.com/project-error/npwd) phone. Players read the mails that other resources send them, for example about deliveries or fines.

## Dependencies
- [qbx_core](https://github.com/Qbox-project/qbx_core)
- [ox_lib](https://github.com/overextended/ox_lib)
- [oxmysql](https://github.com/overextended/oxmysql)
- [npwd](https://github.com/project-error/npwd)

## Installation
The Qbox txAdmin recipes already install this app. Follow these steps to add it to an existing server.

1. Download `npwd_qbx_mail.zip` from the [latest release](https://github.com/Qbox-project/npwd_qbx_mail/releases/latest) and place the `npwd_qbx_mail` folder in the `resources` directory. The app is ready to use, you don't have to build it. The folder must keep its name
2. Create the `player_mails` table with the statement from the recipe's [qbox.sql](https://github.com/Qbox-project/txAdminRecipe/blob/main/qbox.sql)
3. Add the app to the `apps` list in the `config.json` of npwd:
    ```json
    "apps": ["npwd_qbx_mail"]
    ```
4. Start the app in your `server.cfg`, after `qbx_core` and before `npwd`:
    ```cfg
    ensure npwd_qbx_mail
    ensure npwd
    ```

## Development
This repository contains only the source code of the app. Install [Node.js](https://nodejs.org) 24 and build the app into `web/dist`:

```sh
git clone https://github.com/Qbox-project/npwd_qbx_mail.git
cd npwd_qbx_mail
npx pnpm@9 install
npx pnpm@9 build
```

Keep MUI at 5.15.5, components such as Avatar crash with the phone's theme in newer versions.

## Screenshots
![dark_inbox](https://github.com/Qbox-project/npwd_qbx_mail/assets/7904473/88bf707e-528c-4af8-8650-9fb289754a7f) ![dark_message](https://github.com/Qbox-project/npwd_qbx_mail/assets/7904473/0c71cda6-5fd2-4cf6-adf8-4dccf6b560be)
![light_inbox](https://github.com/Qbox-project/npwd_qbx_mail/assets/7904473/d0e9386d-740f-4b9d-af14-3e343d70593a) ![light_message](https://github.com/Qbox-project/npwd_qbx_mail/assets/7904473/88619014-5485-4c26-9677-bfee7f7c857f)
