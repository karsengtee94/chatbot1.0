# Auto-Reply Server

A simple Node.js + Express backend with a beautiful web interface that automatically replies to messages using the Google Gemini API.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file in the root directory with your Gemini API key:
```
GEMINI_API_KEY=your-actual-api-key-here
```

Get your API key from: https://makersuite.google.com/app/apikey

**Note:** Create a `.env` file manually in the project root with the content above.

3. Start the server:
```bash
node server.js
```

or

```bash
npm start
```

## Usage

### Using the Web Interface:
1. Start the server (if not already running):
```bash
node server.js
```

2. Open `index.html` in your web browser:
   - Simply double-click the `index.html` file, or
   - Right-click and select "Open with" your preferred browser
   - Or use a local server: `npx http-server` and visit `http://localhost:8080`

3. Start chatting in the beautiful interface!

### Using the API Directly:

**Test the server:**
```bash
curl http://localhost:3000/
```

**Send a message for auto-reply:**
```bash
curl -X POST http://localhost:3000/reply \
  -H "Content-Type: application/json" \
  -d '{"message":"Hello! How are you?"}'
```

**Response:**
```json
{
  "reply": "I'm doing well! How can I help you today?"
}
```

## API Endpoints

- `GET /` - Health check (returns "Auto-reply server running")
- `POST /reply` - Receives JSON with `message` field and returns AI-generated reply

## Example Request
```json
{
  "message": "What's the weather today?"
}
```

## Example Response
```json
{
  "reply": "I don't have access to real-time weather data..."
}
```

## Features

- ✅ Beautiful, modern chat interface (`index.html`)
- ✅ Real-time message display with timestamps
- ✅ Typing indicators
- ✅ Responsive design (works on desktop and mobile)
- ✅ REST API for integration with other platforms

## Connect to Other Platforms

You can connect this server to:
- ✅ Built-in web interface (already included!)
- Website frontend
- WhatsApp webhook
- Slack bot
- Discord bot
- Any platform that can make HTTP POST requests

