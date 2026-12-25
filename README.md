# Pixels to Reality: The Cyber Arcade

**THIS PROJECT DEVELOPMENT HAS BEEN MOVED TO [p2r-web](https://github.com/YuZann81/p2r-web)**.

A landing page for the Pixels to Reality: The Cyber Arcade event, built with Next.js, React, TypeScript, and Tailwind CSS.

## View

Start the development server and open `http://localhost:3000` in your browser to view the webpage.

## Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/mahendra-febrian/pixel-to-reality.git
   cd pixel-to-reality
   ```

2. Install dependencies:

   ```bash
   pnpm install
   ```

3. *(Optional)* Configure the API base URL by creating a `.env.local` file. If omitted, it defaults to `https://api.razzan.site/p2r/v1`:

   ```env
   NEXT_PUBLIC_P2R_API_BASE_URL=https://api.razzan.site/p2r/v1
   ```

## Usage

Run the development server:

```bash
pnpm dev
```

Other available scripts:

- `pnpm build` — Build the application for production.
- `pnpm start` — Start the production server after building.
- `pnpm lint` — Run ESLint across the project.
- `pnpm test` — Run the Jest test suite (`pnpm test:watch` for watch mode).

### Notes

- The **Games** section fetches game entries from the configured P2R API (`/karyas`) and falls back to static sample content from `lib/content.ts` if the API returns no data or cannot be reached.
- Some copy, the **Merchandise** order form, and the **Chat Admin** modal currently use placeholder content and UI-only state.
