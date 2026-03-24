# 📖 NoteVault: Exhaustive Phase-by-Phase Roadmap

This document serves as the master blueprint for building the NoteVault SaaS platform. Every phase includes the specific files, routes, and logic required.

---

## 🛠️ Phase 0: Setup & Architecture
*Goal: Zero-to-hero project scaffolding.*

1.  **Environment Setup**:
    *   Initialize `backend/package.json`.
    *   Configure `.env`: `PORT`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`.
2.  **Server Initialization (`server.js`)**:
    *   Express + Middleware (CORS, JSON Parser, Helmet for security).
    *   Global error handler (`/middleware/errorHandler.js`).
    *   404 handler (`/middleware/notFound.js`).
3.  **Supabase Config (`/src/config/supabase.js`)**:
    *   Exporting `supabase` (Anon) and `supabaseAdmin` (Service Role) clients.

---

## 🗄️ Phase 1: Database & RLS Mastery (Completed/Refined)
*Goal: Secure data isolation at the database layer.*

1.  **Tables**:
    *   `profiles`: (id (UUID), username, email, full_name, avatar_url).
    *   `folders`: (id, user_id, name, parent_id, created_at).
    *   `notes`: (id, user_id, title, content, folder_id, is_deleted, updated_at).
    *   `note_history`: (id, note_id, old_title, old_content, changed_at).
2.  **Triggers (SQL)**:
    *   `update_timestamp()` triggers for all tables.
    *   `archive_note_version()`: Captures old state before any update to `notes`.
3.  **Row Level Security (RLS)**:
    *   Enable RLS on all tables.
    *   `CREATE POLICY "Users can only access their own data" ON notes FOR ALL USING (auth.uid() = user_id);` (Repeat for folders, etc.).

---

## 🔐 Phase 2: Auth Middleware & Secure Access
*Goal: Protecting the API.*

1.  **Requirement**: Connect Express with Supabase Auth.
2.  **File**: `src/middleware/auth.js`:
    ```javascript
    export const protect = async (req, res, next) => {
      const token = req.headers.authorization?.split(' ')[1];
      if (!token) return res.status(401).json({ message: 'Unauthorized' });
      const { data: { user }, error } = await supabase.auth.getUser(token);
      if (error || !user) return res.status(401).json({ message: 'Invalid token' });
      req.user = user;
      next();
    };
    ```
3.  **Verification**: Test with a dummy token to ensure 401 response and valid token to allow request.

---

## 📝 Phase 3: The CRUD Logic (Folders & Notes)
*Goal: Implementing the business logic layer.*

### 🛠️ Folder Services (`src/services/folderService.js`)
*   `getAllFolders(userId)`: Fetches hierarchical tree.
*   `createFolder(userId, name, parentId)`: Creates a new folder.
*   `deleteFolder(userId, id)`: Deletes folder and recursively handles nested items.

### 🛠️ Note Services (`src/services/noteService.js`)
*   `getNotes(userId, query)`: Fetches notes with search/pagination.
*   `createNote(userId, data)`: Maps request to DB insert.
*   `softDeleteNote(userId, id)`: Updates `is_deleted = true`.

### 🛣️ Routes (`src/routes/noteRoutes.js`)
*   `router.get('/', protect, noteController.getNotes)`
*   `router.post('/', protect, noteController.createNote)`
*   `router.patch('/:id', protect, noteController.updateNote)`
*   `router.delete('/:id', protect, noteController.deleteNote)`

---

## 🏷️ Phase 4: Tags & Performance Search
*Goal: Organizing data at scale.*

1.  **Junction Table (`note_tags`)**: Links notes to multiple tags.
2.  **Tag Services**: `addTagToNote`, `removeTagFromNote`.
3.  **Search Logic**: Implement PostgreSQL Full-Text Search using `tsvector` and `plainto_tsquery`.
4.  **Indexes**: `CREATE INDEX idx_note_fts ON notes USING GIN (to_tsvector('english', title || ' ' || content));`.

---

## ⏱️ Phase 5: "Time Travel" & Restore
*Goal: Accessing the trigger-based history.*

1.  **History Endpoint**: `GET /api/notes/:id/history` (fetches from `note_history`).
2.  **Restore Logic**: 
    1.  Fetch specific version by ID.
    2.  Check ownership.
    3.  Update the `notes` table with `old_title` and `old_content`.
    4.  The trigger automatically handles archiving the "current" version *before* restoration.

---

---

## 💻 Phase 6: Frontend Architecture (React + Vite)
*Goal: Building a high-performance, Notion-like UI.*

1.  **Tech Stack**: Vite, React, Tailwind CSS, Axios, Lucide React (icons).
2.  **State Management (`/src/context/AuthContext.js`)**: 
    *   Implementing a provider that stores the JWT and user profile.
    *   Hook: `const { user, login, logout } = useAuth();`.
3.  **UI Components**:
    *   **Sidebar**: Fetching and rendering hierarchical folders.
    *   **NoteList**: Displaying cards with titles, dates, and tag snippets.
    *   **Editor**: Integrating a Markdown/Rich Text library (e.g., Tiptap or React-Quill).
4.  **Routing (`App.jsx`)**: Protected routes for Dashboard and Settings using `React Router`.

---

## 📊 Phase 7: Analytics (Database Intelligence)
*Goal: Providing users with insights into their productivity.*

1.  **Backend Services**:
    *   `getStats(userId)`: Total notes, folders, and tag counts.
    *   `getActivityHeatmap(userId)`: Count of notes per day for the last 365 days.
2.  **SQL Logic**:
    *   **Window Functions**: `RANK() OVER (PARTITION BY tag_id ORDER BY usage_count DESC)` to find top tags.
    *   **Aggregations**: `COUNT(*)` and `DATE_TRUNC('month', created_at)` for growth charts.
3.  **Frontend Dashboard**: Using `Recharts` or `Chart.js` to visualize the backend stats.

---

## 🤝 Phase 8: Collaboration & Public Sharing
*Goal: Moving from solo notes to a social/team ecosystem.*

1.  **Database Expansion**:
    *   `note_permissions`: Links `note_id` and `user_id` with a `role` (viewer, editor).
2.  **Complex RLS**:
    ```sql
    CREATE POLICY "Can access shared notes" ON notes 
    FOR SELECT USING (
      auth.uid() = user_id OR 
      EXISTS (SELECT 1 FROM note_permissions WHERE note_id = id AND user_id = auth.uid())
    );
    ```
3.  **Public Links**: Creating a `share_token` (UUID) that allows unauthenticated GET access via a specific `/api/public/notes/:token` route.

---

## ☁️ Phase 9: Cloud Storage & Real-time Sync
*Goal: Handling binary data and live updates.*

1.  **Supabase Storage**:
    *   Create a `notes-assets` bucket.
    *   API logic to sign upload URLs for profile pictures and note attachments.
2.  **Websockets (Real-time)**:
    *   Enable Supabase Realtime for the `notes` table.
    *   Frontend listener to update note content immediately when changed on another device.
3.  **File Management**: Keeping track of file metadata in a `file_attachments` table.

---

## 🧠 Phase 10: AI Layer (Intelligent Assistance)
*Goal: Transforming data into organized knowledge.*

1.  **Vector Store**:
    *   Enable `pgvector` extension in PostgreSQL.
    *   Table: `note_embeddings` (note_id, embedding vector).
2.  **AI Services**:
    *   **Semantic Search**: Query vectors matching the search term's embedding.
    *   **Auto-Summarization**: Generating a 2-sentence summary for long notes.
    *   **Smart Tagging**: Suggesting folders based on similar note embeddings.
3.  **API Integration**: Creating a background job to update embeddings whenever a note is saved.

---

## 🏆 Final SaaS Checklist
*   [x] Phase 0-5: Secure Backend Engine
*   [x] Phase 6: Modern React UI
*   [x] Phase 7: Data Intelligence
*   [x] Phase 8: Collaboration Security
*   [x] Phase 9: Real-time & Storage
*   [x] Phase 10: AI Optimization
