# Whispr — Anonymous Campus Social App

Whispr is a mobile app for university students to post anonymous confessions, send anonymous crushes and buy and sell on a campus marketplace, all under a generated alias.

## Features

- **Confession feed.** Five reaction types and five categories (confession, hot take, rant, wholesome, after dark), sorted by trending or recent.
- **Crush Corner.** Send an anonymous crush; when it's mutual, both sides are revealed.
- **Marketplace.** Listings by category with condition, price validation and a "mark as sold" flow.
- **Karma system.** Users earn karma for posting, reacting, sending crushes and listing items, and unlock achievements on their profile.
- **After Dark mode.** A different UI between 10 pm and 5 am.
- **Media.** Image uploads on posts and listings.

## Anti-abuse

- Every text input is trimmed and length-limited
- Cooldown on reactions; users can't react to their own posts
- Karma only for adding a reaction, never for removing it, so it can't be farmed
- Duplicate-crush prevention
- Users can delete their own posts, crushes and listings

## Tech stack

| Layer | Tools |
|---|---|
| App | Expo 54, React Native 0.81, Expo Router, React Context, TanStack Query |
| API | Express 5, Multer for uploads |
| Data | Supabase (PostgreSQL), Drizzle ORM |
| Language | TypeScript |

## Structure

```
app/(tabs)/     # Feed, Crush, Market, Profile screens
components/     # ConfessionCard, CrushCard, MarketCard, CommentSection, KarmaBadge…
lib/            # Supabase client, API config, app context, storage layer
server/         # Express API: posts, comments, media upload
shared/schema.ts      # Drizzle schema
supabase_setup.sql    # Database setup
```

## Run locally

```bash
npm install
# Set EXPO_PUBLIC_SUPABASE_URL and EXPO_PUBLIC_SUPABASE_ANON_KEY in .env
# Run supabase_setup.sql in the Supabase SQL editor
npx expo start
```

## Author

**Olimi Archangel**, Electrical Engineering, Kampala International University. Founder of [IRUGA](https://github.com/OLIMIARC/iruga).
