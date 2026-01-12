# Learning Quest 🚀📚

A gamified learning app for kids with **Math** and **Reading Comprehension** quests!

## Features

### 🔒 Secret Key Protection

- **Password-protected access** - Prevents unauthorized users from accessing your app
- **One-time entry per device** - Kids enter the key once, it's saved in localStorage
- **Simple & effective** - Keeps your API costs under control
- **Parent-controlled** - You set the secret key via environment variable

### 📊 Two Quest Types

#### 🔢 Math Quests

- 8 problems per worksheet
- Grade-appropriate (K-8th grade)
- Fun, themed problems (video games, animals, adventures)
- Types: addition, subtraction, multiplication, division, word problems
- AI adapts difficulty based on previous performance

#### 📖 Reading Quests

- Age-appropriate short stories (100-250 words)
- Fun topics kids love: animals, space, adventures, friendship, dinosaurs
- 5 comprehension questions per story:
  - **Detail questions** - Testing recall (who, what, when, where)
  - **Main idea** - Understanding the central message
  - **Inference** - Reading between the lines
  - **Vocabulary** - Word meaning and author's purpose
- Stories adjust to grade level complexity

### 🎮 Gamification

- **XP System** - Earn points for completing quests
- **10 Levels** - From "Learning Newbie" 🐣 to "Knowledge Legend" 👑
- **10 Achievements** - Unlock badges for milestones
- **Streak Tracking** - Daily practice streaks with 🔥 counter
- **Activity Calendar** - GitHub-style contribution graph
- **Mascot** - Friendly emoji companion with encouraging messages

### 💰 Optional Rewards System (Parent-Controlled)

- **Environment Variable Toggle** - Enable/disable via `NEXT_PUBLIC_ENABLE_REWARDS`
- **Fixed Rate** - 1000 XP = $1 (kids can't change this)
- **Milestone-Based** - Rewards for levels & achievements (not per-session)
- **Claim System** - Kids actively claim rewards when earned
- **Designed for intrinsic motivation** - Keeps learning fun, rewards as bonus

When disabled: Pure gamification without any money references

### 📈 Progress Tracking

- **GitHub-style Activity Map** - 12 weeks of history
- **Color-coded by accuracy** - Green = 90%+, Yellow = 60-74%, etc.
- **Separate tracking** - Math (emerald) vs Reading (blue) distinguished
- **Daily summaries** - AI-generated encouraging feedback
- **Adaptive difficulty** - Uses past performance to adjust future quests

## Reading Comprehension Ideas

### Good Question Types by Grade Level:

**K-2nd Grade:**

- Who is in the story?
- What happened first/last?
- Where does the story take place?
- How does the character feel?
- Simple vocabulary (what does X mean?)

**3rd-5th Grade:**

- What is the main idea?
- Why did the character do X?
- What might happen next?
- Compare two characters
- Author's purpose questions

**6th-8th Grade:**

- Analyze character motivations
- Identify themes
- Make inferences about unstated information
- Evaluate author's choices
- Context clues for complex vocabulary

### Story Themes That Work Well:

✅ **Great for Kids:**

- Animals on adventures
- Friendship and teamwork
- Overcoming challenges
- Space exploration
- Sports and games
- Funny situations
- Mystery solving
- Acts of kindness
- Learning new skills

❌ **Avoid:**

- Adult topics
- Scary/intense content
- Long, descriptive passages
- Abstract philosophical concepts (for younger grades)

### Tips for Effective Reading Practice:

1. **Keep stories SHORT** - Kids stay engaged with 100-250 words
2. **Use simple sentences** for younger grades, complex for older
3. **Include dialogue** - Makes stories more engaging
4. **End with a lesson** - Subtle moral/takeaway
5. **Match vocabulary to grade** - Challenge without frustrating
6. **Make it relatable** - Topics kids encounter in their lives

## Technical Details

### Storage

- **localStorage** - Browser-based, no backend needed
- **Per-device** - Each browser/device has separate progress
- **Persistent** - Data survives page refreshes
- **Privacy-first** - All data stays on user's device

### AI Generation

- **Claude Sonnet 4** - Latest Anthropic model
- **Adaptive** - Uses previous summaries to personalize
- **Context-aware** - Remembers what worked/didn't work
- **Grade-appropriate** - Adjusts complexity automatically

### Cost

- Math: ~$0.006 per quest
- Reading: ~$0.008 per quest
- Monthly (1/day): ~$0.21-0.24
- Very affordable for family use!

## Setup

1. Clone the repo
2. Copy `.env.example` to `.env.local`
3. Add your Anthropic API key
4. **Set your secret key** (important!)
5. (Optional) Set `NEXT_PUBLIC_ENABLE_REWARDS=true`
6. Deploy to Vercel

See `DEPLOYMENT.md` for detailed instructions.

### Environment Variables

```bash
ANTHROPIC_API_KEY=sk-ant-your-key-here
NEXT_PUBLIC_SECRET_KEY=your-secret-password-123
NEXT_PUBLIC_ENABLE_REWARDS=false  # or true
```

**Important:** Change the default secret key before deploying!

## Multiple Kids

**Option 1: Separate Browser Profiles**

- Create a browser profile for each kid
- Easiest solution, built into most browsers

**Option 2: Kid Selector (requires code change)**
Add a dropdown to select which kid is playing:

```javascript
const [selectedKid, setSelectedKid] = useState('alice');
const storageKey = `${selectedKid}-learning-activity-v3`;
```

## Future Ideas

- [ ] Math fact flashcards
- [ ] Spelling practice
- [ ] Science questions
- [ ] History trivia
- [ ] Custom story themes (let parents add topics)
- [ ] Print worksheets option
- [ ] Parent dashboard
- [ ] Offline mode
- [ ] Multiple choice for younger kids
- [ ] Audio read-aloud for stories

## License

MIT - Build whatever you want with this!

## Contributing

This is a personal project, but feel free to fork and customize for your own family!

---

Built with ❤️ for curious young learners
