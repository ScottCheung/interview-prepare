<!-- @format -->

第一部分：About yourself（Introduction）
第二部分：Projects（项目经历）
第三部分：BQ Story（行为问题故事库）
第四部分：Professional（专业问题）
第五部分：Company Research（公司研究）
第六部分：反问（Questions）
第七部分：Interview Tips

The purpose of this application is to help a software engineer organise interview preparation materials, practise interview questions, track progress, and improve over time.

The first version is a personal productivity tool.

The architecture should be simple, maintainable, and easy to extend into a full SaaS product in the future.

Features:

1. Personal Dashboard (Home)

Today's Focus: 3 main sections

- Daily Task: checkbox list for today's plan
- Quick Actions: 3 buttons: Start Mock Interview, Review Project, Study Topic
- Stats Chart: small chart showing today's/week's progress

2. Interview Content

7 sections (from your outline):

1. About yourself (Introduction)
2. Projects
3. BQ Story
4. Professional (Tech Questions)
5. Company Research
6. Questions (to ask interviewer)
7. Interview Tips

Under "Professional", there should be sub-categories:

- React
- JavaScript
- HTML/CSS
- .NET
- Other (for custom topics)

Each topic can have multiple questions.

3. Content Details Page

When user clicks "React" -> "Why Next.js?" -> Content page:

- Title
- Content textarea
- Status: Todo / In Progress / Completed
- Last Updated
- Buttons:
  - Start Mock Interview
  - Share

4. Mock Interview Mode

When user clicks "Start Mock Interview":

- Show content in "Interview Mode"
- Timer display (optional)
- Share button (generates a private shareable link)

5. Projects

Each project has:

- Name
- Description
- Your contribution
- Challenges
- Learnings
- Related questions

6. Stats & Progress

Weekly/monthly view showing:

- Total topics completed
- Projects completed
- Mock interviews conducted
- Streak calendar

7. Settings

- Name
- Email
- Timezone
- Preferred tech stack

8. Share Feature

Each content page has a "Share" button that generates:

- Unique private URL
- Copy button
- QR code (optional)
- Password protection (future)

9. Admin Panel

- Manage all users
- Manage all content
- View stats

Tech Stack Recommendations:

Frontend:

- Next.js 16 (App Router)
- Tailwind CSS
- TypeScript
- Lucide React
- Recharts (for charts)

Backend:

- Next.js API Routes OR tRPC
- TypeScript
- Prisma OR Drizzle

Database:

- PostgreSQL

Authentication:

- NextAuth.js

Future SaaS Features:

- Multi-user workspaces
- Team collaboration
- AI feedback
- Interview analytics
- Premium templates
- Mobile app
- API for integrators

Deliverables:

- Full Next.js app source code
- Database schema
- Deployment instructions
- API documentation
