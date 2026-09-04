# Feishu

## Select Platform Domain

When creating a bot, you need to select the **Platform Domain** in the **Adapter Configuration** section:

- **Feishu (open.feishu.cn)**: For mainland China Feishu users (default)
- **Lark (open.larksuite.com)**: For overseas Lark users
- **Custom**: For private deployment users

![Select Platform Domain](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_platform_domain.png)

> [!WARNING]
> If you select overseas Lark, make sure to use the `open.larksuite.com` domain, otherwise the connection may fail. For private deployment users, please select custom and fill in the corresponding domain based on your actual deployment address.

## One-Click Setup (Recommended)

LangBot supports one-click Feishu app creation with automatic credential filling — no manual copy-paste needed.

1. Open LangBot WebUI, go to **Bots > Create Bot**
2. Enter a bot name, select `Feishu` as the platform/adapter
3. In the **One-Click Create App** section that appears, click the **Start** button

![One-Click Create Feishu App](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_oneclick_qrcode.png)

4. Scan the QR code with Feishu. On your phone, you'll see the Feishu Open Platform's bot creation page
5. Choose to **use an existing app** or **create a new one**:

![Select on Phone](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_select_or_create_bot.png)

If you choose an existing app, a list of your apps will be shown:

![Select Existing App](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_select_existing.png)

6. After authorization, the phone will show "Configuration Successful", and app_id / app_secret will be **auto-filled** in the LangBot WebUI

![Config Success](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_config_success.png)

7. **Manually fill in the bot name** — it must match the Feishu bot name, otherwise the bot won't receive messages in groups

![Fill Bot Name](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_fill_bot_name.png)

8. Click **Submit** to complete

---

## Create Bot

Go to the [Feishu Open Platform](https://open.feishu.cn/app), log in, and create an enterprise self-built application or store application. [(difference introduction)](https://open.feishu.cn/document/platform-overveiw/overview)

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_01.png)

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_02.png)

Add bot capability to the application:
![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_03.png)

Add the permissions shown in the image in the permission management:

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_04.png)

If card streaming permissions are required, additionally add the following card creation and update permissions as shown in the image:

![img_1.png](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/en/usage/platforms/../../../images/zh/deploy/bots/lark/lark_14.png)

> [!WARNING]
> If you need to change the default card template, you need to modify the card template in the platform adapter's code yourself.

### Connect to LangBot

Find `app_id` and `app_secret` on the `Credentials and Basic Information` page.

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_05.png)

Open LangBot's Webui configuration page, create a new bot

Fill in the relevant information in the form

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/connect_to_langbot.png)

Streaming related:
![Streaming related](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/en/usage/platforms/../../../images/zh/deploy/bots/lark/connect_to_langbot01.png)

After filling in, start LangBot. If configured successfully, the log will show `[01-29 23:42:56.796] manager.py (68) - [INFO] : Initializing platform adapter 1: lark`, keep LangBot running.

> [!WARNING]
> By default, WebSocket long connection mode is used, corresponding to the long connection subscription below. But in some cases (such as international version of Feishu), long connection mode is not available, in which case you need to use Webhook mode, corresponding to the `Send events to developer server` mode, please refer to the following configuration:
>
> - `enable-webhook`: Set to `true`
> - `encrypt-key`: Set to `Encrypt Key` in the `Encryption Strategy` of the `Events and Callbacks` page
>
> Note that in Webhook mode, LangBot needs to be deployed on a server with a public IP, and ensure that the firewall has opened the port configured above.
> [!TIP]
> **No public server?** [LangBot Cloud](https://space.langbot.app/cloud) includes built-in domain and HTTPS — get Lark bots working out of the box.

### Configure Event Subscription

Go to the `Events and Callbacks` page, configure the subscription method as `Long Connection`:

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_07.png)

And add the event: `Receive Messages`

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_08.png)

Set up `Callback Configuration`, select the long connection callback (use webhook if using webhook mode)

![Set up callback configuration](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_16.png)

Add the callback `Card Callback Interaction`

![Add callback](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_17.png)

> [!WARNING]
> Webhook mode configuration method:
>
> ![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_13.png)
>
> Please start LangBot first, fill in the Webhook address obtained from LangBot here.

### Publish Bot

Click `Create Version` at the top, fill in the version number and other information, click `Save` below.

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_09.png)

Add the bot to a Feishu group to use it:

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_10.png)

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_11.png)

Private chat can also be used directly

![alt text](https://raw.githubusercontent.com/langbot-app/langbot-docs/main/images/zh/deploy/bots/lark/lark_12.png)

## Common Issues
- Store app bots cannot respond to chat messages immediately after creation/saving. Due to the [app_ticket event](https://open.feishu.cn/document/server-docs/application-v6/event/app_ticket-events) delay mechanism, you need to wait about 2 minutes before it can work normally.
