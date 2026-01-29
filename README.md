# Shalom AI - Personal Finance Engine

An AI-powered personal finance and retirement planning app built with React Native and Expo.

## Features

- **Budget Input**: Enter your current savings/budget
- **Income Slider**: Adjust your annual income level from $30k to $500k
- **AI Investment Strategy**: Generate personalized investment strategies using OpenAI
  - Asset allocation recommendations (stocks, bonds, real estate, cash)
  - Risk level assessment
  - Projected annual returns
  - Specific investment recommendations
- **Retirement Projection**: View first-year retirement budget projections
  - Estimated monthly and yearly income
  - Detailed expense breakdown
  - Monthly surplus calculation

## Design

The app features a beautiful purple, gold, and silver color palette with green vine accents:
- Primary: Purple gradient background (#8B5CF6 to #4C1D95)
- Accent: Gold (#F59E0B) for buttons and highlights
- Details: Silver for text and UI elements
- Nature: Green vines as decorative elements

## Tech Stack

- **Framework**: Expo SDK 53 + React Native 0.76.7
- **State Management**: Zustand with AsyncStorage persistence
- **Styling**: NativeWind (TailwindCSS for React Native)
- **AI Integration**: OpenAI API (GPT-4) for investment strategy generation
- **Navigation**: React Navigation (Native Stack)

## Project Structure

```
src/
├── api/
│   ├── investment-ai.ts      # AI service for generating strategies and projections
│   ├── chat-service.ts        # OpenAI/Anthropic/Grok API clients
│   └── ...
├── screens/
│   └── HomeScreen.tsx         # Main app screen
├── navigation/
│   └── AppNavigator.tsx       # Navigation setup
├── state/
│   └── financeStore.ts        # Zustand store for app state
└── ...
```

## How It Works

1. User enters their current budget/savings
2. User adjusts their annual income using the slider
3. User taps "Generate AI Strategy" button
4. AI analyzes their financial situation and generates:
   - A personalized investment strategy with asset allocation
   - Risk assessment and projected returns
   - Specific investment recommendations
5. AI projects their first year of retirement including:
   - Estimated retirement income
   - Detailed expense breakdown
   - Monthly surplus

## Usage

The app automatically saves your budget and income preferences. The income slider can be adjusted at any time to see how different income levels affect your retirement projections.

Simply tap "Generate AI Strategy" to get new personalized recommendations based on your current inputs.
