# My AI Chat App

A modern AI-powered chat application built with Next.js 15 and Google's Gemini 2.0 Flash model. This application provides a real-time streaming chat interface with AI capabilities.

## Features

- 🤖 **AI-Powered Chat**: Integrated with Google's Gemini 2.0 Flash Experimental model
- ⚡ **Real-time Streaming**: Stream AI responses in real-time using Vercel AI SDK
- 🎨 **Modern UI**: Built with Tailwind CSS 4 and responsive design
- 🌙 **Dark Mode Support**: Automatic dark/light mode based on system preferences
- 📱 **Mobile Responsive**: Optimized for all device sizes
- ⚡ **Fast Development**: Powered by Turbopack for lightning-fast hot reloads

## Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org) with App Router
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com)
- **AI Integration**: [Vercel AI SDK](https://sdk.vercel.ai/docs) with Google's Gemini
- **Language**: TypeScript
- **Package Manager**: pnpm
- **Fonts**: Geist Sans & Geist Mono

## Prerequisites

Before running this project, make sure you have:

- Node.js 18+ installed
- pnpm installed (`npm install -g pnpm`)
- A Google AI API key (get one from [Google AI Studio](https://aistudio.google.com/app/apikey))

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd my-ai-app
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Set up environment variables**
   Create a `.env.local` file in the root directory:
   ```env
   GOOGLE_GENERATIVE_AI_API_KEY=your_google_ai_api_key_here
   ```

4. **Run the development server**
   ```bash
   pnpm dev
   ```

5. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## Project Structure

```
my-ai-app/
├── app/
│   ├── api/
│   │   └── chat/
│   │       └── route.ts      # API endpoint for chat functionality
│   ├── globals.css           # Global styles with Tailwind
│   ├── layout.tsx            # Root layout component
│   └── page.tsx              # Main chat interface
├── public/                   # Static assets
├── package.json              # Project dependencies and scripts
└── README.md                 # This file
```

## Usage

1. Open the application in your browser
2. Type your message in the input field at the bottom
3. Press Enter or click send to chat with the AI
4. The AI will respond in real-time with streaming text

## Configuration

### AI Model Configuration

The application uses Google's Gemini 2.0 Flash Experimental model. You can modify the model in `app/api/chat/route.ts`:

```typescript
const result = streamText({
  model: google("models/gemini-2.0-flash-exp"),
  messages: convertToModelMessages(messages),
});
```

### Styling Customization

The app uses Tailwind CSS 4 with custom CSS variables for theming. You can customize colors and styling in `app/globals.css`.

## Available Scripts

- `pnpm dev` - Start development server with Turbopack
- `pnpm build` - Build the application for production
- `pnpm start` - Start the production server
- `pnpm lint` - Run ESLint for code quality

## Deployment

### Deploy on Vercel (Recommended)

1. Push your code to a Git repository
2. Visit [Vercel](https://vercel.com) and import your repository
3. Add your `GOOGLE_GENERATIVE_AI_API_KEY` environment variable
4. Deploy!

### Other Platforms

This Next.js application can be deployed on any platform that supports Node.js applications, such as:
- Railway
- Render
- AWS
- Google Cloud Platform
- Digital Ocean

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GOOGLE_GENERATIVE_AI_API_KEY` | Your Google AI API key | Yes |

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

If you encounter any issues or have questions, please open an issue on the GitHub repository.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs) - Learn about Next.js features and API
- [Vercel AI SDK](https://sdk.vercel.ai/docs) - Documentation for the AI SDK
- [Google AI Studio](https://aistudio.google.com) - Get your API key and explore models
- [Tailwind CSS](https://tailwindcss.com/docs) - Utility-first CSS framework
