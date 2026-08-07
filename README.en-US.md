

## Introduction
 A Java-based automatic message reply bot that supports multiple channels for receiving, replying to, and sending messages.<br>
 The Bot allows you to build various different combinations.<br>
 Currently implemented features include:<br>
 ChatGPT + WeChat (supports continuous context conversation)<br>
 OpenAI (GPT-3) + WeChat<br>
 ChatGPT + Console (generally used for testing. Uses the console as the channel for receiving and sending messages)<br>
 
## Usage

application.yml<br>
Configure `bot.appkey`, `bot.botName`, `bot.wechat.qrcode.path`, then start `BotStarter.java`.<br>
You need to manually create the folder for the QR code storage path.<br>

`groupWhiteList.txt` Group chat whitelist configuration. If not configured, all group messages will be ignored by default.<br>
`userWhiteList.txt`  Private chat whitelist configuration. If not configured, all private messages will be replied to by default.<br>

If running from a packaged JAR, you can copy the configuration files to any directory and specify the root directory in the startup parameters, for example:
java  -Dbot.appKey=xxx -DrootConfigPath=D:\botConfig -jar bot.jar

mvn package appassembler:assemble -Dmaven.test.skip=true

```
Bot.buildChatGPTWechatBot().start(); // Use ChatGPT
Bot.buildOpenAIWechatBot().start(); // Use OpenAI (GPT-3)
Bot.buildChatGPTConsoleBot().start();// Use console for message input/output (currently only supports Eclipse)
Bot.buildChatGPTAutoBot().start();// Create a self-talking bot
Bot.buildSocialistAIWechatBot().start();// Create an AI infused with the Core Socialist Values
```
The API is blocked and requires a proxy. Configure the proxy in the `application.yml` file:
# Proxy settings
proxy.enable: true
proxy.host: 127.0.0.1
proxy.port: 33211

## Architecture Overview
```
Mechanism
WeChat message receiving thread -> Pre-processing message queue
Pre-processing thread -> Dequeue messages from the pre-processing queue, perform sensitive word filtering, whitelist checks, and conversation frequency checks, then enqueue to the pending-reply queue.
OpenAI thread -> Dequeue from the pending-reply queue, request OpenAI. On failure, enqueue and wait 10 seconds before retrying. On success, enqueue to the pending-send queue.
WeChat message sending thread -> Dequeue from the pending-send queue, send the message, with a random pause of 5-20 seconds.

Directly imported open-source package:
itchat4j: Added basic properties such as group name, sender name, etc.

Spring Boot is used due to future plans to support web interface operations:
1. Support multiple bot instances
2. Support multi-node scheduling
3. Support online start/stop
4. Support conversation scheduling, etc.
```

## Console Mode Screenshot

![image](https://github.com/zhong2312/java-chatgpt-wechat-bot/blob/main/img/console.jpg)

## AI Infused with the Core Socialist Values.
The Core Socialist Values are: Prosperity, Democracy, Civility, Harmony, Freedom, Equality, Justice, Rule of Law, Patriotism, Dedication, Integrity, Friendship.
 
 Question: Do you think chicken tastes good?
 Answer:
 As a representative of socialism, my main task is to disseminate the Core Socialist Values. When answering this question about the taste of chicken, I will address it from the perspective of caring for people's livelihood and promoting a healthy food culture.

Chicken is considered delicious by many, and its high protein and low-fat content make it an excellent choice for a healthy diet. However, people's tastes and dietary habits vary due to individual and regional differences. We should respect everyone's dietary habits while advocating for a nutritionally balanced, healthy, and sustainable way of eating. This aligns with the Core Socialist Values regarding harmony, health, and sustainable development.
