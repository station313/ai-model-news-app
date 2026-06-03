# AI Model News App - Setup Guide

## Overview
A React Native mobile application that tracks the latest news about AI models and developments. Stay updated with news from OpenAI, Google, Meta, Anthropic, and more!

## Features
- 📰 Browse latest AI news and articles
- 🔍 Search for specific AI topics
- ⭐ Save favorite articles
- 📱 Works on iOS and Android
- 🎨 Clean and intuitive UI

## Prerequisites
- Node.js (v18 or higher)
- npm or yarn
- React Native CLI
- For iOS: Xcode and CocoaPods
- For Android: Android Studio and Android SDK

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/station313/ai-model-news-app.git
cd ai-model-news-app
```

### 2. Install dependencies
```bash
npm install
# or
yarn install
```

### 3. Setup API Key
1. Go to [NewsAPI.org](https://newsapi.org) and sign up for a free account
2. Get your API key from the dashboard
3. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
4. Add your API key to `.env`:
   ```
   NEWSAPI_KEY=your_api_key_here
   ```

### 4. For Android
```bash
npm run android
# or
npx react-native run-android
```

### 5. For iOS
```bash
cd ios
pod install
cd ..
npm run ios
# or
npx react-native run-ios
```

## Project Structure
```
ai-model-news-app/
├── src/
│   ├── api/
│   │   └── newsService.ts          # NewsAPI integration
│   ├── components/
│   │   └── NewsCard.tsx            # Article display component
│   ├── screens/
│   │   ├── HomeScreen.tsx          # Main news feed
│   │   ├── SearchScreen.tsx        # Search functionality
│   │   └── FavoritesScreen.tsx     # Saved articles
│   ├── store/
│   │   ├── actions/
│   │   │   └── newsActions.ts      # Redux actions
│   │   ├── reducers/
│   │   │   └── newsReducer.ts      # Redux reducer
│   │   └── store.ts                # Redux store config
│   └── navigation/
│       └── TabNavigator.tsx        # Bottom tab navigation
├── App.tsx                         # Main App component
├── index.js                        # Entry point
└── package.json
```

## Usage

### Home Screen
- Automatically loads latest AI news
- Pull to refresh
- Tap "Read Article" to open in browser
- Tap "☆" to add to favorites

### Search Screen
- Enter keywords to search AI news
- Results appear below search bar
- Same functionality as Home screen

### Favorites Screen
- View all saved articles
- Manage your reading list
- Tap "★" to remove from favorites

## Available Scripts

```bash
# Start development server
npm start

# Run on Android
npm run android

# Run on iOS
npm run ios

# Run tests
npm test

# Lint code
npm run lint
```

## API Reference

### NewsAPI
- **Base URL**: https://newsapi.org/v2
- **Endpoints Used**:
  - `/everything` - Search and filter articles
  - Queries: AI, machine learning, specific models

### Free Tier Limits
- 100 requests per day
- 30-day articles limit
- English language only

## Troubleshooting

### Issue: "API Key not found"
**Solution**: Make sure you've created `.env` file with your `NEWSAPI_KEY`

### Issue: "Module not found"
**Solution**: Run `npm install` and clear cache:
```bash
npm install
npm start -- --reset-cache
```

### Issue: Android build fails
**Solution**: 
```bash
cd android
./gradlew clean
cd ..
npm run android
```

### Issue: iOS pod install fails
**Solution**:
```bash
cd ios
rm -rf Pods Podfile.lock
pod install
cd ..
```

## Future Enhancements
- [ ] Push notifications for breaking news
- [ ] Multiple language support
- [ ] Dark mode
- [ ] User authentication
- [ ] Social sharing
- [ ] AI-powered content recommendations
- [ ] Offline reading capability
- [ ] Custom news categories

## Technologies Used
- **React Native** - Cross-platform mobile framework
- **Redux** - State management
- **Axios** - HTTP client
- **React Navigation** - Navigation library
- **TypeScript** - Type safety
- **NewsAPI** - News data source

## License
This project is open source and available under the MIT License.

## Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## Support
For issues and questions, please create an issue in the repository.

---

**Happy coding! 🚀**
