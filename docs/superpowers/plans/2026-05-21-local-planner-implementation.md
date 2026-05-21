# 本地日程计划软件 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 创建一个 Windows 本地桌面计划软件，默认显示月历，点击日期后管理当天按顺序排列的任务。

**Architecture:** 使用 Tauri 承担桌面壳、本地 JSON 文件读写、系统托盘和窗口关闭行为；使用 React + TypeScript 构建月历和日任务界面。前端状态通过明确的数据模型和纯函数操作，Tauri 命令只负责持久化读写。

**Tech Stack:** Tauri 2、React、TypeScript、Vite、Vitest、Rust、Serde、Windows 系统托盘。

---

## 文件结构

计划从当前空目录创建项目。

- Create: `package.json`  
  管理前端脚本、依赖和测试命令。
- Create: `index.html`  
  Vite 入口 HTML。
- Create: `vite.config.ts`  
  Vite 与 Vitest 配置。
- Create: `tsconfig.json`  
  TypeScript 配置。
- Create: `src/main.tsx`  
  React 应用入口。
- Create: `src/App.tsx`  
  顶层页面状态，连接月历、日详情和 Tauri 存储接口。
- Create: `src/styles.css`  
  iPhone 日历参考风格的桌面 CSS。
- Create: `src/types.ts`  
  任务、日期、优先级、状态的数据类型。
- Create: `src/dateUtils.ts`  
  日期格式化、月份网格、明天日期计算。
- Create: `src/taskLogic.ts`  
  添加、完成、放弃、推迟、删除、排序、月历摘要选择等纯函数。
- Create: `src/storageClient.ts`  
  前端调用 Tauri 命令读写数据。
- Create: `src/components/MonthCalendar.tsx`  
  月历主界面。
- Create: `src/components/DayDetail.tsx`  
  某一天的任务详情。
- Create: `src/components/TaskItem.tsx`  
  单条任务显示和操作。
- Create: `src/components/PrioritySelect.tsx`  
  高/中/低优先级选择。
- Create: `src/__tests__/dateUtils.test.ts`  
  日期工具测试。
- Create: `src/__tests__/taskLogic.test.ts`  
  任务逻辑测试。
- Create: `src-tauri/Cargo.toml`  
  Tauri 后端 Rust crate 配置。
- Create: `src-tauri/tauri.conf.json`  
  Tauri 应用配置。
- Create: `src-tauri/src/main.rs`  
  Tauri 启动、托盘、关闭隐藏、命令注册。
- Create: `src-tauri/src/planner_store.rs`  
  本地 JSON 数据文件读写、原子写入、错误处理。

## 数据模型

前端和后端共享的 JSON 形状：

```json
{
  "schemaVersion": 1,
  "days": {
    "2026-05-21": {
      "tasks": [
        {
          "id": "task_001",
          "title": "学习 RAG 课程",
          "priority": "high",
          "status": "todo",
          "order": 1,
          "createdAt": "2026-05-21T09:00:00+08:00",
          "updatedAt": "2026-05-21T09:00:00+08:00"
        }
      ]
    }
  }
}
```

状态只保存 `todo`、`completed`、`abandoned`。推迟是操作：把任务移动到明天，并在明天保持 `todo` 状态。

---

### Task 1: 初始化项目结构和基础配置

**Files:**
- Create: `package.json`
- Create: `index.html`
- Create: `vite.config.ts`
- Create: `tsconfig.json`
- Create: `src/main.tsx`
- Create: `src/App.tsx`
- Create: `src/styles.css`

- [ ] **Step 1: 创建前端依赖配置**

写入 `package.json`：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "test": "vitest run",
    "tauri": "tauri"
  },
  "dependencies": {
    "@tauri-apps/api": "^2.0.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@tauri-apps/cli": "^2.0.0",
    "@vitejs/plugin-react": "^4.3.4",
    "jsdom": "^25.0.1",
    "typescript": "^5.7.2",
    "vite": "^6.0.0",
    "vitest": "^2.1.8"
  }
}
```

- [ ] **Step 2: 创建 Vite 入口文件**

写入 `index.html`：

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>本地日程计划</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

- [ ] **Step 3: 创建 TypeScript 和 Vite 配置**

写入 `tsconfig.json`：

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ES2020"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src"],
  "references": []
}
```

写入 `vite.config.ts`：

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    globals: true
  }
});
```

- [ ] **Step 4: 创建最小 React 入口**

写入 `src/main.tsx`：

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./styles.css";

ReactDOM.createRoot(document.getElementById("root") as HTMLElement).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

写入 `src/App.tsx`：

```tsx
export default function App() {
  return (
    <main className="app-shell">
      <p>本地日程计划</p>
    </main>
  );
}
```

写入 `src/styles.css`：

```css
:root {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  color: #111111;
  background: #fafafa;
}

body {
  margin: 0;
}

.app-shell {
  min-height: 100vh;
  background: #fafafa;
}
```

- [ ] **Step 5: 安装依赖并验证前端构建**

Run:

```bash
npm install
npm run build
```

Expected:

```text
vite build
✓ built
```

- [ ] **Step 6: Commit**

```bash
git add package.json package-lock.json index.html vite.config.ts tsconfig.json src/main.tsx src/App.tsx src/styles.css
git commit -m "chore: initialize planner frontend"
```

---

### Task 2: 实现日期工具

**Files:**
- Create: `src/dateUtils.ts`
- Test: `src/__tests__/dateUtils.test.ts`

- [ ] **Step 1: 写日期工具失败测试**

写入 `src/__tests__/dateUtils.test.ts`：

```ts
import { addDays, formatDateKey, getMonthGrid } from "../dateUtils";

describe("dateUtils", () => {
  it("formats a date key as YYYY-MM-DD", () => {
    expect(formatDateKey(new Date(2026, 4, 21))).toBe("2026-05-21");
  });

  it("adds days without mutating the input date", () => {
    const date = new Date(2026, 4, 21);
    const tomorrow = addDays(date, 1);

    expect(formatDateKey(tomorrow)).toBe("2026-05-22");
    expect(formatDateKey(date)).toBe("2026-05-21");
  });

  it("creates a Sunday-first month grid with 42 cells", () => {
    const cells = getMonthGrid(2026, 4);

    expect(cells).toHaveLength(42);
    expect(formatDateKey(cells[0].date)).toBe("2026-04-26");
    expect(formatDateKey(cells[5].date)).toBe("2026-05-01");
    expect(cells[5].isCurrentMonth).toBe(true);
    expect(cells[0].isCurrentMonth).toBe(false);
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run:

```bash
npm test -- src/__tests__/dateUtils.test.ts
```

Expected:

```text
FAIL src/__tests__/dateUtils.test.ts
Cannot find module '../dateUtils'
```

- [ ] **Step 3: 实现日期工具**

写入 `src/dateUtils.ts`：

```ts
export type MonthCell = {
  date: Date;
  dateKey: string;
  dayNumber: number;
  isCurrentMonth: boolean;
};

export function formatDateKey(date: Date): string {
  const year = date.getFullYear();
  const month = `${date.getMonth() + 1}`.padStart(2, "0");
  const day = `${date.getDate()}`.padStart(2, "0");
  return `${year}-${month}-${day}`;
}

export function addDays(date: Date, days: number): Date {
  const next = new Date(date);
  next.setDate(next.getDate() + days);
  return next;
}

export function getMonthGrid(year: number, monthIndex: number): MonthCell[] {
  const firstDay = new Date(year, monthIndex, 1);
  const gridStart = addDays(firstDay, -firstDay.getDay());

  return Array.from({ length: 42 }, (_, index) => {
    const date = addDays(gridStart, index);
    return {
      date,
      dateKey: formatDateKey(date),
      dayNumber: date.getDate(),
      isCurrentMonth: date.getMonth() === monthIndex
    };
  });
}
```

- [ ] **Step 4: 运行测试确认通过**

Run:

```bash
npm test -- src/__tests__/dateUtils.test.ts
```

Expected:

```text
PASS src/__tests__/dateUtils.test.ts
```

- [ ] **Step 5: Commit**

```bash
git add src/dateUtils.ts src/__tests__/dateUtils.test.ts
git commit -m "feat: add calendar date utilities"
```

---

### Task 3: 实现任务数据类型和纯逻辑

**Files:**
- Create: `src/types.ts`
- Create: `src/taskLogic.ts`
- Test: `src/__tests__/taskLogic.test.ts`

- [ ] **Step 1: 写任务逻辑失败测试**

写入 `src/__tests__/taskLogic.test.ts`：

```ts
import {
  abandonTask,
  addTask,
  completeTask,
  deleteTask,
  postponeTask,
  selectCalendarSummary,
  uncompleteTask
} from "../taskLogic";
import type { PlannerData } from "../types";

function emptyData(): PlannerData {
  return { schemaVersion: 1, days: {} };
}

describe("taskLogic", () => {
  it("adds tasks to the selected day in order", () => {
    const data = addTask(emptyData(), "2026-05-21", "学习 RAG", "high", "now");
    const tasks = data.days["2026-05-21"].tasks;

    expect(tasks).toHaveLength(1);
    expect(tasks[0]).toMatchObject({
      title: "学习 RAG",
      priority: "high",
      status: "todo",
      order: 1
    });
  });

  it("completes and uncompletes a task without changing order", () => {
    const data = addTask(emptyData(), "2026-05-21", "学习 RAG", "high", "now");
    const taskId = data.days["2026-05-21"].tasks[0].id;

    const completed = completeTask(data, "2026-05-21", taskId, "later");
    expect(completed.days["2026-05-21"].tasks[0].status).toBe("completed");
    expect(completed.days["2026-05-21"].tasks[0].order).toBe(1);

    const restored = uncompleteTask(completed, "2026-05-21", taskId, "again");
    expect(restored.days["2026-05-21"].tasks[0].status).toBe("todo");
    expect(restored.days["2026-05-21"].tasks[0].order).toBe(1);
  });

  it("postpones a task to tomorrow as todo and removes it from the original day", () => {
    const data = addTask(emptyData(), "2026-05-21", "买生活用品", "low", "now");
    const taskId = data.days["2026-05-21"].tasks[0].id;

    const next = postponeTask(data, "2026-05-21", taskId, "2026-05-22", "later");

    expect(next.days["2026-05-21"].tasks).toHaveLength(0);
    expect(next.days["2026-05-22"].tasks).toHaveLength(1);
    expect(next.days["2026-05-22"].tasks[0]).toMatchObject({
      title: "买生活用品",
      priority: "low",
      status: "todo",
      order: 1
    });
  });

  it("abandons and deletes tasks", () => {
    const data = addTask(emptyData(), "2026-05-21", "临时任务", "medium", "now");
    const taskId = data.days["2026-05-21"].tasks[0].id;

    const abandoned = abandonTask(data, "2026-05-21", taskId, "later");
    expect(abandoned.days["2026-05-21"].tasks[0].status).toBe("abandoned");

    const deleted = deleteTask(abandoned, "2026-05-21", taskId);
    expect(deleted.days["2026-05-21"].tasks).toHaveLength(0);
  });

  it("selects the calendar summary from high priority todo first", () => {
    let data = addTask(emptyData(), "2026-05-21", "中优先级", "medium", "now");
    data = addTask(data, "2026-05-21", "高优先级", "high", "later");

    expect(selectCalendarSummary(data, "2026-05-21")).toBe("高优先级");
  });
});
```

- [ ] **Step 2: 运行测试确认失败**

Run:

```bash
npm test -- src/__tests__/taskLogic.test.ts
```

Expected:

```text
FAIL src/__tests__/taskLogic.test.ts
Cannot find module '../taskLogic'
```

- [ ] **Step 3: 实现类型**

写入 `src/types.ts`：

```ts
export type TaskPriority = "high" | "medium" | "low";
export type TaskStatus = "todo" | "completed" | "abandoned";

export type PlannerTask = {
  id: string;
  title: string;
  priority: TaskPriority;
  status: TaskStatus;
  order: number;
  createdAt: string;
  updatedAt: string;
};

export type PlannerDay = {
  tasks: PlannerTask[];
};

export type PlannerData = {
  schemaVersion: 1;
  days: Record<string, PlannerDay>;
};
```

- [ ] **Step 4: 实现任务纯逻辑**

写入 `src/taskLogic.ts`：

```ts
import type { PlannerData, PlannerTask, TaskPriority, TaskStatus } from "./types";

function cloneData(data: PlannerData): PlannerData {
  return {
    schemaVersion: 1,
    days: Object.fromEntries(
      Object.entries(data.days).map(([dateKey, day]) => [
        dateKey,
        { tasks: day.tasks.map((task) => ({ ...task })) }
      ])
    )
  };
}

function ensureDay(data: PlannerData, dateKey: string) {
  if (!data.days[dateKey]) {
    data.days[dateKey] = { tasks: [] };
  }
}

function normalizeOrders(tasks: PlannerTask[]): PlannerTask[] {
  return [...tasks]
    .sort((a, b) => a.order - b.order)
    .map((task, index) => ({ ...task, order: index + 1 }));
}

function createId(now: string, title: string): string {
  const base = `${now}-${title}-${Math.random().toString(36).slice(2)}`;
  return `task_${btoa(unescape(encodeURIComponent(base))).replace(/[^a-zA-Z0-9]/g, "").slice(0, 16)}`;
}

export function addTask(
  data: PlannerData,
  dateKey: string,
  title: string,
  priority: TaskPriority,
  now: string
): PlannerData {
  const next = cloneData(data);
  ensureDay(next, dateKey);
  const tasks = normalizeOrders(next.days[dateKey].tasks);
  const task: PlannerTask = {
    id: createId(now, title),
    title,
    priority,
    status: "todo",
    order: tasks.length + 1,
    createdAt: now,
    updatedAt: now
  };
  next.days[dateKey].tasks = [...tasks, task];
  return next;
}

function updateTaskStatus(
  data: PlannerData,
  dateKey: string,
  taskId: string,
  status: TaskStatus,
  now: string
): PlannerData {
  const next = cloneData(data);
  ensureDay(next, dateKey);
  next.days[dateKey].tasks = next.days[dateKey].tasks.map((task) =>
    task.id === taskId ? { ...task, status, updatedAt: now } : task
  );
  return next;
}

export function completeTask(data: PlannerData, dateKey: string, taskId: string, now: string): PlannerData {
  return updateTaskStatus(data, dateKey, taskId, "completed", now);
}

export function uncompleteTask(data: PlannerData, dateKey: string, taskId: string, now: string): PlannerData {
  return updateTaskStatus(data, dateKey, taskId, "todo", now);
}

export function abandonTask(data: PlannerData, dateKey: string, taskId: string, now: string): PlannerData {
  return updateTaskStatus(data, dateKey, taskId, "abandoned", now);
}

export function deleteTask(data: PlannerData, dateKey: string, taskId: string): PlannerData {
  const next = cloneData(data);
  ensureDay(next, dateKey);
  next.days[dateKey].tasks = normalizeOrders(next.days[dateKey].tasks.filter((task) => task.id !== taskId));
  return next;
}

export function postponeTask(
  data: PlannerData,
  fromDateKey: string,
  taskId: string,
  toDateKey: string,
  now: string
): PlannerData {
  const next = cloneData(data);
  ensureDay(next, fromDateKey);
  ensureDay(next, toDateKey);

  const sourceTasks = next.days[fromDateKey].tasks;
  const task = sourceTasks.find((item) => item.id === taskId);
  if (!task) return next;

  next.days[fromDateKey].tasks = normalizeOrders(sourceTasks.filter((item) => item.id !== taskId));
  const targetTasks = normalizeOrders(next.days[toDateKey].tasks);
  next.days[toDateKey].tasks = [
    ...targetTasks,
    {
      ...task,
      status: "todo",
      order: targetTasks.length + 1,
      updatedAt: now
    }
  ];
  return next;
}

export function selectCalendarSummary(data: PlannerData, dateKey: string): string | null {
  const tasks = data.days[dateKey]?.tasks ?? [];
  const todoTasks = normalizeOrders(tasks).filter((task) => task.status === "todo");
  const highTask = todoTasks.find((task) => task.priority === "high");
  return highTask?.title ?? todoTasks[0]?.title ?? null;
}
```

- [ ] **Step 5: 运行测试确认通过**

Run:

```bash
npm test -- src/__tests__/taskLogic.test.ts
```

Expected:

```text
PASS src/__tests__/taskLogic.test.ts
```

- [ ] **Step 6: Commit**

```bash
git add src/types.ts src/taskLogic.ts src/__tests__/taskLogic.test.ts
git commit -m "feat: add planner task logic"
```

---

### Task 4: 实现月历界面

**Files:**
- Create: `src/components/MonthCalendar.tsx`
- Modify: `src/App.tsx`
- Modify: `src/styles.css`

- [ ] **Step 1: 创建月历组件**

写入 `src/components/MonthCalendar.tsx`：

```tsx
import { getMonthGrid, formatDateKey } from "../dateUtils";
import type { PlannerData } from "../types";
import { selectCalendarSummary } from "../taskLogic";

type MonthCalendarProps = {
  data: PlannerData;
  visibleDate: Date;
  selectedDateKey: string;
  onSelectDate: (dateKey: string) => void;
  onPreviousMonth: () => void;
  onNextMonth: () => void;
  onToday: () => void;
};

const WEEKDAYS = ["日", "一", "二", "三", "四", "五", "六"];
const MONTH_NAMES = ["一月", "二月", "三月", "四月", "五月", "六月", "七月", "八月", "九月", "十月", "十一月", "十二月"];

export function MonthCalendar({
  data,
  visibleDate,
  selectedDateKey,
  onSelectDate,
  onPreviousMonth,
  onNextMonth,
  onToday
}: MonthCalendarProps) {
  const year = visibleDate.getFullYear();
  const month = visibleDate.getMonth();
  const cells = getMonthGrid(year, month);
  const todayKey = formatDateKey(new Date());

  return (
    <section className="calendar-panel" aria-label="月历">
      <header className="calendar-toolbar">
        <button type="button" className="pill-button" onClick={onPreviousMonth}>‹</button>
        <button type="button" className="pill-button" onClick={onToday}>今天</button>
        <button type="button" className="pill-button" onClick={onNextMonth}>›</button>
      </header>

      <div className="calendar-title-row">
        <p className="calendar-year">{year} 年</p>
        <h1>{MONTH_NAMES[month]}</h1>
      </div>

      <div className="weekday-grid">
        {WEEKDAYS.map((day) => (
          <div key={day} className="weekday-cell">{day}</div>
        ))}
      </div>

      <div className="month-grid">
        {cells.map((cell) => {
          const summary = selectCalendarSummary(data, cell.dateKey);
          const isSelected = selectedDateKey === cell.dateKey;
          const isToday = todayKey === cell.dateKey;

          return (
            <button
              key={cell.dateKey}
              type="button"
              className={[
                "day-cell",
                cell.isCurrentMonth ? "" : "day-cell-muted",
                isSelected ? "day-cell-selected" : "",
                isToday ? "day-cell-today" : ""
              ].join(" ")}
              onClick={() => onSelectDate(cell.dateKey)}
            >
              <span className="day-number">{cell.dayNumber}</span>
              {summary ? <span className="task-summary">{summary}</span> : null}
            </button>
          );
        })}
      </div>
    </section>
  );
}
```

- [ ] **Step 2: 接入 App**

替换 `src/App.tsx`：

```tsx
import { useState, type FormEvent } from "react";
import { MonthCalendar } from "./components/MonthCalendar";
import { formatDateKey } from "./dateUtils";
import type { PlannerData } from "./types";

const initialData: PlannerData = {
  schemaVersion: 1,
  days: {}
};

export default function App() {
  const [data] = useState<PlannerData>(initialData);
  const [visibleDate, setVisibleDate] = useState(() => new Date());
  const [selectedDateKey, setSelectedDateKey] = useState(() => formatDateKey(new Date()));

  return (
    <main className="app-shell">
      <MonthCalendar
        data={data}
        visibleDate={visibleDate}
        selectedDateKey={selectedDateKey}
        onSelectDate={setSelectedDateKey}
        onPreviousMonth={() => setVisibleDate(new Date(visibleDate.getFullYear(), visibleDate.getMonth() - 1, 1))}
        onNextMonth={() => setVisibleDate(new Date(visibleDate.getFullYear(), visibleDate.getMonth() + 1, 1))}
        onToday={() => {
          const today = new Date();
          setVisibleDate(today);
          setSelectedDateKey(formatDateKey(today));
        }}
      />
    </main>
  );
}
```

- [ ] **Step 3: 添加月历样式**

追加到 `src/styles.css`：

```css
button {
  font: inherit;
}

.calendar-panel {
  padding: 32px 42px;
}

.calendar-toolbar {
  display: flex;
  gap: 10px;
  justify-content: flex-end;
  margin-bottom: 24px;
}

.pill-button {
  border: 0;
  border-radius: 999px;
  background: #ffffff;
  box-shadow: 0 8px 28px rgba(0, 0, 0, 0.08);
  padding: 10px 18px;
  cursor: pointer;
}

.calendar-title-row {
  margin-bottom: 20px;
}

.calendar-year {
  margin: 0 0 8px;
  color: #666666;
  font-size: 18px;
}

.calendar-title-row h1 {
  margin: 0;
  font-size: 64px;
  line-height: 1;
  font-weight: 800;
}

.weekday-grid,
.month-grid {
  display: grid;
  grid-template-columns: repeat(7, minmax(96px, 1fr));
}

.weekday-cell {
  border-bottom: 1px solid #e7e7e7;
  color: #777777;
  padding: 10px 8px;
}

.day-cell {
  min-height: 112px;
  border: 0;
  border-bottom: 1px solid #eeeeee;
  background: transparent;
  padding: 10px 8px;
  text-align: left;
  cursor: pointer;
}

.day-cell-muted {
  color: #9a9a9a;
}

.day-number {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 42px;
  height: 42px;
  border-radius: 50%;
  font-size: 28px;
  font-weight: 750;
}

.day-cell-selected .day-number,
.day-cell-today .day-number {
  background: #ef4444;
  color: #ffffff;
}

.task-summary {
  display: block;
  max-width: 100%;
  width: fit-content;
  margin-top: 8px;
  border-radius: 6px;
  background: #ead0ff;
  color: #6e3990;
  padding: 3px 8px;
  font-size: 13px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

- [ ] **Step 4: 构建验证**

Run:

```bash
npm run build
```

Expected:

```text
✓ built
```

- [ ] **Step 5: Commit**

```bash
git add src/App.tsx src/components/MonthCalendar.tsx src/styles.css
git commit -m "feat: add month calendar view"
```

---

### Task 5: 实现日详情和任务操作界面

**Files:**
- Create: `src/components/DayDetail.tsx`
- Create: `src/components/TaskItem.tsx`
- Create: `src/components/PrioritySelect.tsx`
- Modify: `src/App.tsx`
- Modify: `src/styles.css`

- [ ] **Step 1: 创建优先级选择组件**

写入 `src/components/PrioritySelect.tsx`：

```tsx
import type { TaskPriority } from "../types";

type PrioritySelectProps = {
  value: TaskPriority;
  onChange: (value: TaskPriority) => void;
};

export function PrioritySelect({ value, onChange }: PrioritySelectProps) {
  return (
    <select className="priority-select" value={value} onChange={(event) => onChange(event.target.value as TaskPriority)}>
      <option value="high">高</option>
      <option value="medium">中</option>
      <option value="low">低</option>
    </select>
  );
}
```

- [ ] **Step 2: 创建任务行组件**

写入 `src/components/TaskItem.tsx`：

```tsx
import type { PlannerTask } from "../types";

type TaskItemProps = {
  task: PlannerTask;
  onToggleComplete: () => void;
  onPostpone: () => void;
  onAbandon: () => void;
  onDelete: () => void;
};

const PRIORITY_LABEL = {
  high: "高",
  medium: "中",
  low: "低"
};

export function TaskItem({ task, onToggleComplete, onPostpone, onAbandon, onDelete }: TaskItemProps) {
  const completed = task.status === "completed";
  const abandoned = task.status === "abandoned";

  return (
    <li className={["task-item", completed ? "task-completed" : "", abandoned ? "task-abandoned" : ""].join(" ")}>
      <label className="task-main">
        <input type="checkbox" checked={completed} onChange={onToggleComplete} disabled={abandoned} />
        <span className="task-title">{task.title}</span>
      </label>
      <span className={`priority-badge priority-${task.priority}`}>{PRIORITY_LABEL[task.priority]}</span>
      <div className="task-actions">
        <button type="button" onClick={onPostpone} disabled={completed || abandoned}>推迟</button>
        <button type="button" onClick={onAbandon} disabled={completed || abandoned}>放弃</button>
        <button type="button" onClick={onDelete}>删除</button>
      </div>
    </li>
  );
}
```

- [ ] **Step 3: 创建日详情组件**

写入 `src/components/DayDetail.tsx`：

```tsx
import { useState } from "react";
import { PrioritySelect } from "./PrioritySelect";
import { TaskItem } from "./TaskItem";
import type { PlannerTask, TaskPriority } from "../types";

type DayDetailProps = {
  dateKey: string;
  tasks: PlannerTask[];
  onAddTask: (title: string, priority: TaskPriority) => void;
  onToggleComplete: (taskId: string, completed: boolean) => void;
  onPostpone: (taskId: string) => void;
  onAbandon: (taskId: string) => void;
  onDelete: (taskId: string) => void;
};

export function DayDetail({
  dateKey,
  tasks,
  onAddTask,
  onToggleComplete,
  onPostpone,
  onAbandon,
  onDelete
}: DayDetailProps) {
  const [title, setTitle] = useState("");
  const [priority, setPriority] = useState<TaskPriority>("medium");
  const sortedTasks = [...tasks].sort((a, b) => a.order - b.order);

  function submitTask(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const trimmed = title.trim();
    if (!trimmed) return;
    onAddTask(trimmed, priority);
    setTitle("");
    setPriority("medium");
  }

  return (
    <aside className="day-detail" aria-label="当天任务">
      <header>
        <p className="detail-label">日期详情</p>
        <h2>{dateKey}</h2>
      </header>

      <form className="task-form" onSubmit={submitTask}>
        <input value={title} onChange={(event) => setTitle(event.target.value)} placeholder="写下一个任务" />
        <PrioritySelect value={priority} onChange={setPriority} />
        <button type="submit">添加</button>
      </form>

      <ul className="task-list">
        {sortedTasks.map((task) => (
          <TaskItem
            key={task.id}
            task={task}
            onToggleComplete={() => onToggleComplete(task.id, task.status !== "completed")}
            onPostpone={() => onPostpone(task.id)}
            onAbandon={() => onAbandon(task.id)}
            onDelete={() => onDelete(task.id)}
          />
        ))}
      </ul>
    </aside>
  );
}
```

- [ ] **Step 4: 在 App 中接入任务操作**

替换 `src/App.tsx`：

```tsx
import { useState } from "react";
import { DayDetail } from "./components/DayDetail";
import { MonthCalendar } from "./components/MonthCalendar";
import { addDays, formatDateKey } from "./dateUtils";
import {
  abandonTask,
  addTask,
  completeTask,
  deleteTask,
  postponeTask,
  uncompleteTask
} from "./taskLogic";
import type { PlannerData, TaskPriority } from "./types";

const initialData: PlannerData = {
  schemaVersion: 1,
  days: {}
};

function nowIso() {
  return new Date().toISOString();
}

export default function App() {
  const [data, setData] = useState<PlannerData>(initialData);
  const [visibleDate, setVisibleDate] = useState(() => new Date());
  const [selectedDateKey, setSelectedDateKey] = useState(() => formatDateKey(new Date()));
  const selectedTasks = data.days[selectedDateKey]?.tasks ?? [];

  return (
    <main className="app-shell app-layout">
      <MonthCalendar
        data={data}
        visibleDate={visibleDate}
        selectedDateKey={selectedDateKey}
        onSelectDate={setSelectedDateKey}
        onPreviousMonth={() => setVisibleDate(new Date(visibleDate.getFullYear(), visibleDate.getMonth() - 1, 1))}
        onNextMonth={() => setVisibleDate(new Date(visibleDate.getFullYear(), visibleDate.getMonth() + 1, 1))}
        onToday={() => {
          const today = new Date();
          setVisibleDate(today);
          setSelectedDateKey(formatDateKey(today));
        }}
      />
      <DayDetail
        dateKey={selectedDateKey}
        tasks={selectedTasks}
        onAddTask={(title: string, priority: TaskPriority) => {
          setData((current) => addTask(current, selectedDateKey, title, priority, nowIso()));
        }}
        onToggleComplete={(taskId, completed) => {
          setData((current) =>
            completed
              ? completeTask(current, selectedDateKey, taskId, nowIso())
              : uncompleteTask(current, selectedDateKey, taskId, nowIso())
          );
        }}
        onPostpone={(taskId) => {
          const tomorrowKey = formatDateKey(addDays(new Date(`${selectedDateKey}T00:00:00`), 1));
          setData((current) => postponeTask(current, selectedDateKey, taskId, tomorrowKey, nowIso()));
        }}
        onAbandon={(taskId) => {
          setData((current) => abandonTask(current, selectedDateKey, taskId, nowIso()));
        }}
        onDelete={(taskId) => {
          setData((current) => deleteTask(current, selectedDateKey, taskId));
        }}
      />
    </main>
  );
}
```

- [ ] **Step 5: 添加日详情样式**

追加到 `src/styles.css`：

```css
.app-layout {
  display: grid;
  grid-template-columns: minmax(680px, 1fr) 380px;
  min-height: 100vh;
}

.day-detail {
  border-left: 1px solid #ececec;
  background: #ffffff;
  padding: 32px 24px;
}

.detail-label {
  margin: 0;
  color: #777777;
}

.day-detail h2 {
  margin: 6px 0 22px;
  font-size: 28px;
}

.task-form {
  display: grid;
  grid-template-columns: 1fr 80px 72px;
  gap: 8px;
  margin-bottom: 20px;
}

.task-form input,
.priority-select {
  border: 1px solid #dedede;
  border-radius: 8px;
  padding: 10px 12px;
}

.task-form button,
.task-actions button {
  border: 0;
  border-radius: 8px;
  background: #111111;
  color: #ffffff;
  padding: 8px 10px;
  cursor: pointer;
}

.task-list {
  display: grid;
  gap: 10px;
  list-style: none;
  margin: 0;
  padding: 0;
}

.task-item {
  display: grid;
  grid-template-columns: 1fr 42px auto;
  align-items: center;
  gap: 10px;
  border: 1px solid #eeeeee;
  border-radius: 8px;
  padding: 10px;
}

.task-main {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 0;
}

.task-title {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.task-completed {
  opacity: 0.45;
}

.task-completed .task-title {
  text-decoration: line-through;
}

.task-abandoned {
  opacity: 0.55;
}

.task-abandoned .task-title {
  color: #777777;
}

.priority-badge {
  border-radius: 6px;
  padding: 3px 8px;
  text-align: center;
  font-size: 13px;
}

.priority-high {
  background: #ffd9df;
  color: #8a2d39;
}

.priority-medium {
  background: #ead0ff;
  color: #6e3990;
}

.priority-low {
  background: #d9f0ff;
  color: #245f7d;
}

.task-actions {
  display: flex;
  gap: 6px;
}

.task-actions button:disabled {
  cursor: default;
  opacity: 0.35;
}
```

- [ ] **Step 6: 构建验证**

Run:

```bash
npm run build
```

Expected:

```text
✓ built
```

- [ ] **Step 7: Commit**

```bash
git add src/App.tsx src/components/DayDetail.tsx src/components/TaskItem.tsx src/components/PrioritySelect.tsx src/styles.css
git commit -m "feat: add day task detail view"
```

---

### Task 6: 实现 Tauri 后端本地 JSON 存储

**Files:**
- Create: `src-tauri/Cargo.toml`
- Create: `src-tauri/tauri.conf.json`
- Create: `src-tauri/src/main.rs`
- Create: `src-tauri/src/planner_store.rs`
- Create: `src/storageClient.ts`
- Modify: `src/App.tsx`

- [ ] **Step 1: 创建 Rust crate 配置**

写入 `src-tauri/Cargo.toml`：

```toml
[package]
name = "local-planner"
version = "0.1.0"
description = "Local desktop planner"
authors = ["local"]
edition = "2021"

[lib]
name = "local_planner_lib"
crate-type = ["staticlib", "cdylib", "rlib"]

[build-dependencies]
tauri-build = { version = "2", features = [] }

[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
tauri = { version = "2", features = ["tray-icon"] }
thiserror = "2"
```

- [ ] **Step 2: 创建 Tauri 配置**

写入 `src-tauri/tauri.conf.json`：

```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "productName": "本地日程计划",
  "version": "0.1.0",
  "identifier": "local.planner.app",
  "build": {
    "beforeDevCommand": "npm run dev",
    "devUrl": "http://localhost:5173",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../dist"
  },
  "app": {
    "windows": [
      {
        "title": "本地日程计划",
        "width": 1180,
        "height": 780,
        "minWidth": 980,
        "minHeight": 640
      }
    ]
  }
}
```

- [ ] **Step 3: 实现后端数据存储**

写入 `src-tauri/src/planner_store.rs`：

```rust
use serde::{Deserialize, Serialize};
use std::{
    collections::BTreeMap,
    fs,
    path::{Path, PathBuf},
};

#[derive(Debug, Serialize, Deserialize, Clone)]
#[serde(rename_all = "camelCase")]
pub struct PlannerData {
    pub schema_version: u8,
    pub days: BTreeMap<String, PlannerDay>,
}

#[derive(Debug, Serialize, Deserialize, Clone)]
pub struct PlannerDay {
    pub tasks: Vec<PlannerTask>,
}

#[derive(Debug, Serialize, Deserialize, Clone)]
#[serde(rename_all = "camelCase")]
pub struct PlannerTask {
    pub id: String,
    pub title: String,
    pub priority: String,
    pub status: String,
    pub order: u32,
    pub created_at: String,
    pub updated_at: String,
}

impl Default for PlannerData {
    fn default() -> Self {
        Self {
            schema_version: 1,
            days: BTreeMap::new(),
        }
    }
}

fn data_path(app_handle: &tauri::AppHandle) -> Result<PathBuf, String> {
    let dir = app_handle
        .path()
        .app_data_dir()
        .map_err(|err| format!("无法获取应用数据目录: {err}"))?;
    fs::create_dir_all(&dir).map_err(|err| format!("无法创建应用数据目录: {err}"))?;
    Ok(dir.join("planner-data.json"))
}

pub fn load(app_handle: &tauri::AppHandle) -> Result<PlannerData, String> {
    let path = data_path(app_handle)?;
    if !path.exists() {
        let data = PlannerData::default();
        save_to_path(&path, &data)?;
        return Ok(data);
    }

    let text = fs::read_to_string(&path).map_err(|err| format!("无法读取数据文件: {err}"))?;
    serde_json::from_str(&text).map_err(|err| format!("数据文件不是有效 JSON，请先备份并修复 planner-data.json: {err}"))
}

pub fn save(app_handle: &tauri::AppHandle, data: PlannerData) -> Result<(), String> {
    let path = data_path(app_handle)?;
    save_to_path(&path, &data)
}

fn save_to_path(path: &Path, data: &PlannerData) -> Result<(), String> {
    let temp_path = path.with_extension("json.tmp");
    let text = serde_json::to_string_pretty(data).map_err(|err| format!("无法序列化数据: {err}"))?;
    fs::write(&temp_path, text).map_err(|err| format!("无法写入临时数据文件: {err}"))?;
    fs::rename(&temp_path, path).map_err(|err| format!("无法保存数据文件: {err}"))?;
    Ok(())
}
```

- [ ] **Step 4: 注册 Tauri 命令**

写入 `src-tauri/src/main.rs`：

```rust
mod planner_store;

use planner_store::PlannerData;
use tauri::{Manager, WindowEvent};

#[tauri::command]
fn load_planner_data(app: tauri::AppHandle) -> Result<PlannerData, String> {
    planner_store::load(&app)
}

#[tauri::command]
fn save_planner_data(app: tauri::AppHandle, data: PlannerData) -> Result<(), String> {
    planner_store::save(&app, data)
}

fn main() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![load_planner_data, save_planner_data])
        .on_window_event(|window, event| {
            if let WindowEvent::CloseRequested { api, .. } = event {
                api.prevent_close();
                let _ = window.hide();
            }
        })
        .setup(|app| {
            let handle = app.handle();
            let _tray = tauri::tray::TrayIconBuilder::new()
                .tooltip("本地日程计划")
                .on_tray_icon_event(move |tray, event| {
                    if let tauri::tray::TrayIconEvent::Click { .. } = event {
                        if let Some(window) = tray.app_handle().get_webview_window("main") {
                            if window.is_visible().unwrap_or(false) {
                                let _ = window.hide();
                            } else {
                                let _ = window.show();
                                let _ = window.set_focus();
                            }
                        }
                    }
                })
                .build(handle)?;
            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("failed to run app");
}
```

- [ ] **Step 5: 创建前端存储客户端**

写入 `src/storageClient.ts`：

```ts
import { invoke } from "@tauri-apps/api/core";
import type { PlannerData } from "./types";

export async function loadPlannerData(): Promise<PlannerData> {
  return invoke<PlannerData>("load_planner_data");
}

export async function savePlannerData(data: PlannerData): Promise<void> {
  await invoke("save_planner_data", { data });
}
```

- [ ] **Step 6: App 接入加载和保存**

在 `src/App.tsx` 中加入 `useEffect` 和存储函数，最终文件结构保持如下核心逻辑：

```tsx
import { useEffect, useState } from "react";
import { DayDetail } from "./components/DayDetail";
import { MonthCalendar } from "./components/MonthCalendar";
import { addDays, formatDateKey } from "./dateUtils";
import { loadPlannerData, savePlannerData } from "./storageClient";
import {
  abandonTask,
  addTask,
  completeTask,
  deleteTask,
  postponeTask,
  uncompleteTask
} from "./taskLogic";
import type { PlannerData, TaskPriority } from "./types";

const initialData: PlannerData = {
  schemaVersion: 1,
  days: {}
};

function nowIso() {
  return new Date().toISOString();
}

export default function App() {
  const [data, setData] = useState<PlannerData>(initialData);
  const [loadError, setLoadError] = useState<string | null>(null);
  const [saveError, setSaveError] = useState<string | null>(null);
  const [loaded, setLoaded] = useState(false);
  const [visibleDate, setVisibleDate] = useState(() => new Date());
  const [selectedDateKey, setSelectedDateKey] = useState(() => formatDateKey(new Date()));
  const selectedTasks = data.days[selectedDateKey]?.tasks ?? [];

  useEffect(() => {
    loadPlannerData()
      .then((loadedData) => {
        setData(loadedData);
        setLoaded(true);
      })
      .catch((error) => {
        setLoadError(String(error));
        setLoaded(true);
      });
  }, []);

  useEffect(() => {
    if (!loaded || loadError) return;
    savePlannerData(data).catch((error) => setSaveError(String(error)));
  }, [data, loaded, loadError]);

  if (loadError) {
    return <main className="app-shell error-panel">数据读取失败：{loadError}</main>;
  }

  return (
    <main className="app-shell app-layout">
      {saveError ? <div className="save-error">保存失败：{saveError}</div> : null}
      <MonthCalendar
        data={data}
        visibleDate={visibleDate}
        selectedDateKey={selectedDateKey}
        onSelectDate={setSelectedDateKey}
        onPreviousMonth={() => setVisibleDate(new Date(visibleDate.getFullYear(), visibleDate.getMonth() - 1, 1))}
        onNextMonth={() => setVisibleDate(new Date(visibleDate.getFullYear(), visibleDate.getMonth() + 1, 1))}
        onToday={() => {
          const today = new Date();
          setVisibleDate(today);
          setSelectedDateKey(formatDateKey(today));
        }}
      />
      <DayDetail
        dateKey={selectedDateKey}
        tasks={selectedTasks}
        onAddTask={(title: string, priority: TaskPriority) => {
          setSaveError(null);
          setData((current) => addTask(current, selectedDateKey, title, priority, nowIso()));
        }}
        onToggleComplete={(taskId, completed) => {
          setSaveError(null);
          setData((current) =>
            completed
              ? completeTask(current, selectedDateKey, taskId, nowIso())
              : uncompleteTask(current, selectedDateKey, taskId, nowIso())
          );
        }}
        onPostpone={(taskId) => {
          setSaveError(null);
          const tomorrowKey = formatDateKey(addDays(new Date(`${selectedDateKey}T00:00:00`), 1));
          setData((current) => postponeTask(current, selectedDateKey, taskId, tomorrowKey, nowIso()));
        }}
        onAbandon={(taskId) => {
          setSaveError(null);
          setData((current) => abandonTask(current, selectedDateKey, taskId, nowIso()));
        }}
        onDelete={(taskId) => {
          setSaveError(null);
          setData((current) => deleteTask(current, selectedDateKey, taskId));
        }}
      />
    </main>
  );
}
```

- [ ] **Step 7: 添加错误提示样式**

追加到 `src/styles.css`：

```css
.error-panel {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 32px;
  color: #8a2d39;
}

.save-error {
  position: fixed;
  top: 16px;
  left: 50%;
  z-index: 10;
  transform: translateX(-50%);
  border-radius: 8px;
  background: #ffd9df;
  color: #8a2d39;
  padding: 8px 14px;
  box-shadow: 0 8px 28px rgba(0, 0, 0, 0.08);
}
```

- [ ] **Step 8: 构建验证**

Run:

```bash
npm run build
npm run tauri build
```

Expected:

```text
✓ built
Finished release
```

- [ ] **Step 9: Commit**

```bash
git add src-tauri src/storageClient.ts src/App.tsx src/styles.css
git commit -m "feat: persist planner data locally"
```

---

### Task 7: 完成托盘右键菜单和“今天”动作

**Files:**
- Modify: `src-tauri/src/main.rs`
- Modify: `src/App.tsx`

- [ ] **Step 1: 在前端监听跳转今天事件**

在 `src/App.tsx` 的导入区添加 Tauri 事件监听：

```tsx
import { listen } from "@tauri-apps/api/event";
```

在 `useEffect` 区域添加事件监听：

```tsx
useEffect(() => {
  let unlisten: (() => void) | undefined;

  listen("planner:today", () => {
    const today = new Date();
    setVisibleDate(today);
    setSelectedDateKey(formatDateKey(today));
  }).then((handler) => {
    unlisten = handler;
  });

  return () => {
    if (unlisten) unlisten();
  };
}, []);
```

- [ ] **Step 2: 扩展后端托盘菜单**

替换 `src-tauri/src/main.rs`：

```rust
mod planner_store;

use planner_store::PlannerData;
use tauri::{Emitter, Manager, WindowEvent};
use tauri::menu::{Menu, MenuItem};

#[tauri::command]
fn load_planner_data(app: tauri::AppHandle) -> Result<PlannerData, String> {
    planner_store::load(&app)
}

#[tauri::command]
fn save_planner_data(app: tauri::AppHandle, data: PlannerData) -> Result<(), String> {
    planner_store::save(&app, data)
}

fn show_main_window(app: &tauri::AppHandle) {
    if let Some(window) = app.get_webview_window("main") {
        let _ = window.show();
        let _ = window.set_focus();
    }
}

fn main() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![load_planner_data, save_planner_data])
        .on_window_event(|window, event| {
            if let WindowEvent::CloseRequested { api, .. } = event {
                api.prevent_close();
                let _ = window.hide();
            }
        })
        .setup(|app| {
            let open_item = MenuItem::with_id(app, "open", "打开", true, None::<&str>)?;
            let today_item = MenuItem::with_id(app, "today", "今天", true, None::<&str>)?;
            let exit_item = MenuItem::with_id(app, "exit", "退出", true, None::<&str>)?;
            let menu = Menu::with_items(app, &[&open_item, &today_item, &exit_item])?;

            let _tray = tauri::tray::TrayIconBuilder::new()
                .tooltip("本地日程计划")
                .menu(&menu)
                .on_menu_event(|app, event| match event.id().as_ref() {
                    "open" => show_main_window(app),
                    "today" => {
                        show_main_window(app);
                        let _ = app.emit("planner:today", ());
                    }
                    "exit" => app.exit(0),
                    _ => {}
                })
                .on_tray_icon_event(|tray, event| {
                    if let tauri::tray::TrayIconEvent::Click { .. } = event {
                        if let Some(window) = tray.app_handle().get_webview_window("main") {
                            if window.is_visible().unwrap_or(false) {
                                let _ = window.hide();
                            } else {
                                let _ = window.show();
                                let _ = window.set_focus();
                            }
                        }
                    }
                })
                .build(app)?;
            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("failed to run app");
}
```

- [ ] **Step 3: 构建验证**

Run:

```bash
npm run build
npm run tauri build
```

Expected:

```text
✓ built
Finished release
```

- [ ] **Step 4: 手动验证托盘行为**

Run:

```bash
npm run tauri dev
```

Expected:

```text
点击窗口 X 后窗口隐藏到右下角系统托盘。
点击托盘图标后窗口重新显示。
托盘右键菜单包含 打开、今天、退出。
点击退出后应用完全关闭。
```

- [ ] **Step 5: Commit**

```bash
git add src-tauri/src/main.rs src/App.tsx
git commit -m "feat: add tray menu behavior"
```

---

### Task 8: 最终验证和可用性检查

**Files:**
- Modify only if verification finds issues in files from earlier tasks.

- [ ] **Step 1: 运行前端测试**

Run:

```bash
npm test
```

Expected:

```text
PASS src/__tests__/dateUtils.test.ts
PASS src/__tests__/taskLogic.test.ts
```

- [ ] **Step 2: 运行前端构建**

Run:

```bash
npm run build
```

Expected:

```text
✓ built
```

- [ ] **Step 3: 运行 Tauri 构建**

Run:

```bash
npm run tauri build
```

Expected:

```text
Finished release
```

- [ ] **Step 4: 手动验证核心用户流程**

Run:

```bash
npm run tauri dev
```

验证清单：

```text
应用打开后默认显示当前月。
点击上一月和下一月可以切换月份。
点击今天可以回到今天。
点击任意日期后右侧详情切换到对应日期。
添加任务后任务出现在当天最后。
高/中/低优先级标签显示正确。
完成任务后任务保持原位置，文字删除线，整行虚化。
取消勾选后任务恢复未完成样式。
推迟任务后当天消失，明天出现，状态为未完成。
放弃任务后留在当天，显示放弃样式。
删除任务后从当天消失。
关闭窗口后应用隐藏到托盘。
托盘右键退出后应用完全关闭。
重启应用后任务仍存在。
```

- [ ] **Step 5: Commit 最终修正**

如果 Step 4 发现并修复了问题：

```bash
git add .
git commit -m "fix: polish planner v1 behavior"
```

如果 Step 4 没有发现问题，不创建空提交。
