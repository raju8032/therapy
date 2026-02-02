# MindSpace - AI Therapy Chatbot

A compassionate AI therapy companion built with Claude AI. This web app provides a safe, judgment-free space for emotional support and mental wellness conversations.

## Features

- 💬 **Private & Secure**: No login, no accounts, no data collection
- 🧠 **AI-Powered**: Uses Claude Sonnet 4 for empathetic, thoughtful responses
- 🎨 **Beautiful UI**: Clean, calming interface designed for comfort
- 📱 **Responsive**: Works on desktop, tablet, and mobile
- 🔒 **Your API Key**: You control your own API access

## Important Disclaimer

⚠️ **This is NOT a replacement for professional therapy.** This AI companion provides emotional support and a listening ear, but cannot diagnose conditions or replace licensed mental health professionals. 

**In crisis?** Contact:
- 988 Suicide & Crisis Lifeline (US)
- Emergency services (911)
- Your local crisis hotline

## Setup Instructions

### Deploy to GitHub Pages

1. **Create a new repository** on GitHub
2. **Upload the `index.html` file** to your repository
3. **Enable GitHub Pages**:
   - Go to Settings → Pages
   - Under "Source", select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click Save
4. Your site will be live at `https://yourusername.github.io/yourrepo/`

### Get Your Anthropic API Key

1. Go to [console.anthropic.com](https://console.anthropic.com/)
2. Sign up or log in
3. Navigate to API Keys section
4. Create a new API key
5. Copy the key (starts with `sk-ant-`)

**Note**: API usage has costs. Check [Anthropic's pricing](https://www.anthropic.com/pricing) for current rates. Claude Sonnet 4 is efficient and affordable for personal use.

## How to Use

1. Open the web app
2. Enter your Anthropic API key when prompted
3. Start chatting! The AI will respond empathetically to your messages

Your API key is stored locally in your browser and only sent directly to Anthropic's servers - nowhere else.

## Technical Details

- **Model**: Claude Sonnet 4 (`claude-sonnet-4-20250514`)
- **Framework**: Vanilla HTML/CSS/JavaScript
- **Hosting**: GitHub Pages (static hosting)
- **Dependencies**: None (uses Claude API directly)

## Privacy & Security

✅ **What this app does:**
- Stores your API key in browser localStorage
- Sends messages directly to Anthropic's API
- Keeps conversation in browser memory only

❌ **What this app does NOT do:**
- Store conversations on any server
- Track or log your data
- Require account creation
- Share information with third parties

## Customization

Feel free to modify:
- Colors and styling in the `<style>` section
- System prompt for the AI therapist personality
- UI text and disclaimer messages
- Model parameters (temperature, max_tokens)

## License

This is free and open-source software. Use it however you'd like!

## Support

For issues with:
- **The app**: Check your API key and internet connection
- **Claude API**: Visit [Anthropic's documentation](https://docs.anthropic.com/)
- **Mental health crisis**: Contact professional services immediately

---

Built with 💜 for mental wellness
