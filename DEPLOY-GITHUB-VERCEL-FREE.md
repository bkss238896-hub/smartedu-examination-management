# Host SmartEdu Free With GitHub + Vercel

Use one GitHub repository and two Vercel projects:

```text
MongoDB Atlas Free Database
        ^
        |
Vercel Backend Project: server
        ^
        |
Vercel Frontend Project: client
```

## 1. Create MongoDB Atlas Free Database

1. Go to `https://www.mongodb.com/atlas`.
2. Create a free account.
3. Create a free M0 cluster.
4. Create a database user and password.
5. In Network Access, allow:

```text
0.0.0.0/0
```

6. Copy your connection string:

```text
mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/smartedu_exam_management
```

## 2. Upload Project To GitHub

Create an empty GitHub repository, then run:

```bash
UPLOAD-TO-GITHUB.bat
```

When it asks, paste your GitHub repo URL, for example:

```text
https://github.com/YOUR_USERNAME/smartedu-examination-management.git
```

## 3. Deploy Backend On Vercel

1. Go to `https://vercel.com`.
2. Sign in with GitHub.
3. Add New Project.
4. Import your SmartEdu GitHub repo.
5. Set Root Directory:

```text
server
```

6. Framework Preset:

```text
Other
```

7. Add environment variables:

```env
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=make_a_long_random_secret
JWT_EXPIRES_IN=7d
CLIENT_URL=*
SCHOOL_NAME=SmartEdu Public School
```

8. Deploy.

Your backend URL will look like:

```text
https://smartedu-server.vercel.app
```

Test:

```text
https://smartedu-server.vercel.app/api/health
```

## 4. Seed Online Database

Create `server/.env` locally with your Atlas database:

```env
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=make_a_long_random_secret
JWT_EXPIRES_IN=7d
CLIENT_URL=*
SCHOOL_NAME=SmartEdu Public School
```

Then run:

```bash
cd server
npm run seed
```

## 5. Deploy Frontend On Vercel

1. In Vercel, Add New Project again.
2. Import the same GitHub repo.
3. Set Root Directory:

```text
client
```

4. Framework Preset:

```text
Vite
```

5. Add environment variable:

```env
VITE_API_URL=https://your-backend-vercel-url.vercel.app/api
```

6. Deploy.

Your website URL will look like:

```text
https://smartedu-client.vercel.app
```

## 6. Lock Backend CORS

After frontend deployment works, go back to the backend Vercel project and update:

```env
CLIENT_URL=https://your-frontend-vercel-url.vercel.app
```

Redeploy the backend.

## Important

Keep these as secret environment variables. Do not commit them:

```text
MONGO_URI
JWT_SECRET
```

Free Vercel serverless hosting is fine for demos and small school testing. For heavy real production traffic, move the backend to a paid Node host later.
