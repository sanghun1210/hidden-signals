# Hidden Signals

> Discover insights from underrated news sources that everyone else misses

## What is Hidden Signals?

Most people read the same mainstream news: CNN, Bloomberg, TechCrunch. But the real opportunities and insights often hide in overlooked sources:

- Government technical reports
- Niche regulatory changes
- Cloud provider release notes
- Small startup engineering blogs
- Regional foreign news
- Academic paper releases
- GitHub RFC updates

**Hidden Signals** automatically collects, analyzes, and surfaces these overlooked news items with AI-powered insights explaining why they matter.

## Why This Matters

In the AI era, everyone has access to mainstream information. The competitive advantage comes from:

1. **Information asymmetry**: Knowing what others don't
2. **Early signals**: Catching trends before they go mainstream
3. **Context & interpretation**: Understanding the "why" and "so what"

## Project Status

🚧 **Early Development** - Currently building Phase 0 (infrastructure)

## Architecture

This is a monorepo using pnpm workspaces:

```
hidden-signals/
├── apps/                      # Applications (future)
│   ├── api/                  # Backend API
│   └── newsletter-runner/    # Newsletter generation
│
├── packages/
│   ├── core-domain/          # Domain models & types
│   ├── core-utils/           # Common utilities
│   ├── collector-aws/        # AWS What's New collector
│   ├── collector-regulation/ # Government/regulatory collector
│   └── collector-arxiv/      # Academic papers collector
│
└── scripts/                  # Automation scripts
```

## Tech Stack

- **Language**: TypeScript
- **Runtime**: Node.js 18+
- **Package Manager**: pnpm
- **Build**: Native TypeScript compiler (tsc)

## Development Roadmap

### Phase 0: Infrastructure (Current)
- [x] Monorepo setup
- [x] TypeScript configuration
- [ ] Core domain models
- [ ] Common utilities

### Phase 1: MVP Collector
- [ ] AWS What's New collector
- [ ] Local data storage (JSON)
- [ ] Basic deduplication

### Phase 2: Data Storage
- [ ] SQLite integration
- [ ] Query interface
- [ ] Search & filtering

### Phase 3: Multiple Collectors
- [ ] NIST security advisories
- [ ] EU regulatory updates
- [ ] ArXiv papers (AI/Security)
- [ ] Cloud provider blogs

### Phase 4: AI Insights
- [ ] OpenAI/Claude API integration
- [ ] Auto-summarization
- [ ] Importance scoring
- [ ] Tag generation

### Phase 5: Automation
- [ ] GitHub Actions workflow
- [ ] Scheduled collection
- [ ] Error monitoring

### Phase 6: Newsletter Generation
- [ ] Template system
- [ ] Top N selection logic
- [ ] HTML/Markdown output

## Getting Started

### Prerequisites

- Node.js 18 or higher
- pnpm 8 or higher

```bash
# Install pnpm if you haven't
npm install -g pnpm
```

### Installation

```bash
# Install dependencies
pnpm install

# Build all packages
pnpm build
```

### Development

```bash
# Watch mode for all packages
pnpm dev

# Run a specific collector (when available)
pnpm --filter @hidden-signals/collector-aws start
```

## TypeScript Explained

This project uses **TypeScript** for type safety and better developer experience.

### What is TypeScript?

TypeScript = JavaScript + Type System

```typescript
// JavaScript (no type checking)
function greet(name) {
  return "Hello, " + name;
}
greet(123); // Works but might cause bugs

// TypeScript (with type checking)
function greet(name: string): string {
  return "Hello, " + name;
}
greet(123); // ❌ Error: Argument of type 'number' not assignable to 'string'
```

### Why TypeScript?

1. **Catch errors early**: Before running code
2. **Better IDE support**: Auto-completion, refactoring
3. **Self-documenting**: Types serve as inline documentation
4. **Safer refactoring**: Rename/move with confidence

### Key Concepts

#### 1. Basic Types

```typescript
let name: string = "Hidden Signals";
let count: number = 42;
let isActive: boolean = true;
let tags: string[] = ["aws", "news"];
```

#### 2. Interfaces (Object Types)

```typescript
interface NewsItem {
  id: string;
  title: string;
  url: string;
  publishedAt: Date;
  tags: string[];
}
```

#### 3. Type Safety in Functions

```typescript
function processNews(item: NewsItem): string {
  return item.title; // TypeScript knows 'item' has 'title'
}
```

#### 4. Strict Mode Benefits

Our `tsconfig.json` has `"strict": true"`, which means:

- Can't use variables without declaring types
- Must handle `null` and `undefined` explicitly
- Function parameters must have types

This prevents common bugs!

## Contributing

This is an open-source project. Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

MIT License - see LICENSE file for details

## Author

Built by [@shlee](https://github.com/shlee)

---

**Status**: Active Development | **Version**: 0.1.0 | **Last Updated**: 2025-11-23
