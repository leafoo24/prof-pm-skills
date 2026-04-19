# Stage 5 — React Prototype

Generate a runnable prototype from the four spec files. The prototype lets stakeholders click through every page defined in Stage 3 and demonstrates the flows from Stage 2 with mock data.

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Bundler | Vite 5 | Fast HMR, zero-config |
| UI framework | React 18 | Component model, hooks |
| Component library | Ant Design 5 | Matches typical enterprise UI expectations |
| Icons | `@ant-design/icons` (same version as antd) | Bundled together |
| Dates | `dayjs` | Antd peer dep; already present |
| State | `useState` / `useMemo` only | No Redux/Zustand for a prototype |
| Routing | None — tab/state-based switching | Avoids react-router dependency |

**Do NOT add**: axios, lodash, styled-components, emotion, chart libraries, or any package not directly used in the prototype. Check `package.json` imports before installing anything.

---

## Project Structure

```
prototype/
├── package.json
├── vite.config.js
├── index.html
└── src/
    ├── main.jsx          # React.createRoot, import antd/dist/reset.css
    ├── App.jsx           # Left nav (Ant Design Sider + Menu) + page switcher
    ├── mock/
    │   └── data.js       # All mock data, desensitized
    └── pages/
        └── <PageName>.jsx  # One file per leaf page from Stage 3
```

Shared sub-components (ChatWindow, FileDetailDrawer, etc.) go inside the page file that owns them unless two or more pages need the same component — only then extract to `src/components/`.

---

## `package.json` Minimal Template

```json
{
  "name": "prototype",
  "private": true,
  "version": "0.1.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  },
  "dependencies": {
    "@ant-design/icons": "^5.3.7",
    "antd": "^5.21.6",
    "dayjs": "^1.11.13",
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "vite": "^5.4.21"
  }
}
```

Do not add packages beyond this list unless a feature genuinely requires it. If you add a package, document why in a comment.

---

## Icon Safety Protocol (CRITICAL)

`@ant-design/icons` does **not** export every icon you might imagine. Using a non-existent icon causes a **blank white page at runtime with no visible error in the browser**.

**Before writing any icon import:**

1. Check the icon name against the official icon list or run:
   ```bash
   ls node_modules/@ant-design/icons/lib/icons | grep -i <PartialName>
   ```
2. Only use icons confirmed to exist.
3. When in doubt, use a safe fallback from the list below instead of guessing.

**Always-safe icon substitutions:**

| Intent | Safe icon to use |
|---|---|
| Bookmark / save | `StarOutlined` |
| Favourite | `HeartOutlined` |
| Chat / message | `MessageOutlined` |
| Robot / AI | `RobotOutlined` |
| Document | `FileOutlined` or `FilePdfOutlined` |
| Folder | `FolderOutlined` |
| Upload | `UploadOutlined` |
| Download | `DownloadOutlined` |
| Search | `SearchOutlined` |
| Settings | `SettingOutlined` |
| User | `UserOutlined` |
| Team | `TeamOutlined` |
| Home | `HomeOutlined` |
| Add | `PlusOutlined` |
| Edit | `EditOutlined` |
| Delete | `DeleteOutlined` |
| Close | `CloseOutlined` |
| Check | `CheckOutlined` |
| Info | `InfoCircleOutlined` |
| Warning | `WarningOutlined` |
| Error | `CloseCircleOutlined` |
| Success | `CheckCircleOutlined` |
| Bank / building | `BankOutlined` |
| Eye / preview | `EyeOutlined` |
| Send | `SendOutlined` |
| Refresh | `ReloadOutlined` |

**Never guess**: `BookmarkOutlined`, `PinOutlined`, `TagsOutlined`, `BadgeOutlined`, etc. are NOT exported by `@ant-design/icons` 5.x. Always verify.

---

## Bundle Size Guidelines

Target: ≤ 500 KB gzipped JS. The prototype is for stakeholder demos, not production; keep it lean.

**Import style:**
```js
// ✅ tree-shakeable
import { Button, Table, Input } from 'antd'
import { SearchOutlined, FileOutlined } from '@ant-design/icons'

// ❌ full bundle import — never do this
import antd from 'antd'
import * as Icons from '@ant-design/icons'
```

**Ant Design CSS:**
```js
// In main.jsx — use only the reset, not full antd CSS
import 'antd/dist/reset.css'
```
Ant Design 5 uses CSS-in-JS by default; `reset.css` is all you need.

**Reduce icon count**: Audit all icons at the end of each page. Remove any imported icon not actually rendered in JSX. One unused icon import ≈ 3–8 KB.

**Check bundle size after build:**
```bash
npm run build
# Look for the JS chunk size in the output
# If > 500 KB gzip, identify the largest chunk with:
npx vite-bundle-visualizer  # or just read the build output
```

---

## Mock Data Rules

### Desensitization

All mock data must be generic. Replace with fictional but plausible equivalents:

| Real pattern | Replace with |
|---|---|
| 国家电网公司 | XX能源集团 |
| 安徽省电力公司 | 华东电力集团 |
| 具体省份/城市 + 公司名 | 通用行业名称（如：某省燃气集团） |
| 真实人名 (张三、李四…) | 虚构姓名（姓 + 职位，如：审计部·王工） |
| 内部项目编号 | 虚构编号（如：AUD-2024-001） |
| 具体金额 | 圆整数字（如：1200万元 → 800万元） |

### Structure

```js
// mock/data.js
export const currentUser = { id: 'user-001', name: '王明华', department: '审计一处' }

// Arrays: 6–12 items is enough for a demo; cover all status variants
export const publicFiles = [
  { id: 'pf-001', status: 'active', vectorStatus: 'indexed', … },
  { id: 'pf-002', status: 'active', vectorStatus: 'pending', … },
  { id: 'pf-003', status: 'active', vectorStatus: 'failed', … },
  // …
]
```

Every status enum defined in Stage 1 must appear at least once in the mock data so all UI states are exercisable.

---

## Translating Spec to Components

### Site Map → Pages

Each leaf node in Stage 3 → one `.jsx` file in `pages/`.  
Each branch node → either a tab within a page or a section in the sidebar.

### Sequence Diagram → Mock Interactions

For each flow in Stage 2:
- Success path → clicking the button shows mock result immediately (no real network call)
- Error paths → show via `message.error(…)` or inline Alert, triggered by edge-case mock data or a toggle

### Gherkin → Inline validation

Each Gherkin scenario's `Then` clause → implement as the UI feedback in the component:
- Toast text must match exactly what Stage 4 specifies
- Button disabled states must match the `Given` preconditions

---

## App Shell Pattern

```jsx
// App.jsx skeleton
const NAV_ITEMS = [ /* one per top-level page */ ]
const PAGE_MAP  = { 'page-key': PageComponent, … }

export default function App() {
  const [currentPage, setCurrentPage] = useState('default-page')
  const PageComponent = PAGE_MAP[currentPage]
  return (
    <ConfigProvider theme={{ token: { colorPrimary: '#1677ff' } }}>
      <Layout style={{ minHeight: '100vh' }}>
        <Sider>…<Menu onClick={({ key }) => setCurrentPage(key)} /></Sider>
        <Layout>
          <Header />
          <Content><PageComponent /></Content>
        </Layout>
      </Layout>
    </ConfigProvider>
  )
}
```

---

## Verification Checklist (before reporting Stage 5 complete)

- [ ] `npm install` exits with 0 errors
- [ ] `npm run dev` starts without compile errors; browser shows the app (not blank)
- [ ] `npm run build` exits with 0 errors; JS chunk ≤ 500 KB gzip
- [ ] Every page from Stage 3 is reachable via the nav
- [ ] All status variants in mock data are visible in the UI (indexed/pending/failed, published/draft/suspended, etc.)
- [ ] No real company names, real personal names, or internal project identifiers appear anywhere in the UI
- [ ] No icon import references an unverified icon name
