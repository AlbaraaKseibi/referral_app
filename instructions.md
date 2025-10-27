# Use the official Next.js starter with the App Router
npx create-next-app@latest referral-app \
  --typescript --eslint --tailwind --app --src-dir --import-alias "@/*"
cd referral-app

npm i @prisma/client
npm i -D prisma
npx prisma init
npx prisma migrate dev --name init
