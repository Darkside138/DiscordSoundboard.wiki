# Creating a Discord Bot
1. Go to [https://discord.com/developers/applications/](https://discord.com/developers/applications/)
2. Create a New Application
![image](https://user-images.githubusercontent.com/1179543/161365261-cd176995-ec56-464e-9ec2-e382af0f1bbc.png)
3. Give the application a name
4. Go to the bot tab
![image](https://user-images.githubusercontent.com/1179543/161365300-80c656df-d3f2-4c77-98f5-d3e5f8939b96.png)
5. Click "Add Bot" -> "Yes, do it!"
6. Click "Reset Token"
![image](https://user-images.githubusercontent.com/1179543/161365371-8ec5f214-751a-42c2-bc34-0a5fe2d24fb3.png)
7. Make sure your bot is public:
![image](https://user-images.githubusercontent.com/1179543/161365382-92b2e107-987e-4918-a9db-b9260f24ec5a.png)

# Add your Discord Bot to a Server
1. Retrieve your application/client ID from the OAuth2 tab
![image](https://user-images.githubusercontent.com/1179543/161365500-2c12daee-2ddf-4ba9-b26d-e2e29fff85a6.png)
2. Create an OAuth2 authorization URL (reference [docs](https://discord.com/developers/docs/topics/oauth2#bot-authorization-flow)) Example: https://discord.com/api/oauth2/authorize?client_id=492747769036013578&scope=bot
3. Put the created OAuth2 URL in a browser window and hit enter
4. Select the server you want to invite the bot to from the list of servers:
![image](https://user-images.githubusercontent.com/1179543/161365524-76d90818-341b-48b9-bf17-c64030449de2.png)
5. Click "Authorize"