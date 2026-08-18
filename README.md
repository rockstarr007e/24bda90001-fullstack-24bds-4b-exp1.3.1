# 24bda90001-fullstack-24bds-4b-exp1.3.1
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>Posts &amp; Platform State — Redux Toolkit Preview</title>
<style>
  * { box-sizing: border-box; }
  body {
    font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
    background: #f5f6fa;
    margin: 0;
    color: #1e293b;
  }
  .app { max-width: 900px; margin: 0 auto; padding: 24px; }
  .header { display: flex; align-items: center; gap: 8px; margin-bottom: 2px; }
  .header .dot { width: 10px; height: 10px; border-radius: 50%; background: #4f46e5; }
  h1 { font-size: 1.3rem; margin: 0; letter-spacing: -0.01em; }
  .subtitle { color: #64748b; font-size: 0.85rem; margin: 4px 0 20px; }

  .chips { display: flex; gap: 8px; margin-bottom: 20px; flex-wrap: wrap; }
  .chip {
    border: 1px solid #cbd5e1; background: #fff; border-radius: 999px;
    padding: 6px 14px; cursor: pointer; font-size: 0.85rem; transition: all .15s;
  }
  .chip:hover { border-color: #818cf8; }
  .chip.active { background: #4f46e5; color: #fff; border-color: #4f46e5; }

  .layout { display: grid; grid-template-columns: 280px 1fr; gap: 20px; align-items: start; }
  @media (max-width: 700px) { .layout { grid-template-columns: 1fr; } }

  .card { background: #fff; border: 1px solid #e2e8f0; border-radius: 12px; padding: 16px; }
  .form-title { font-size: 0.85rem; font-weight: 600; color: #334155; margin: 0 0 10px; }
  .add-post-form { display: flex; flex-direction: column; gap: 8px; }
  .add-post-form input, .add-post-form textarea, .add-post-form select {
    padding: 8px 10px; border: 1px solid #cbd5e1; border-radius: 8px; font: inherit; font-size: 0.85rem;
  }
  .add-post-form textarea { resize: none; height: 70px; }
  .add-post-form button {
    padding: 9px; border: none; background: #4f46e5; color: #fff; border-radius: 8px;
    cursor: pointer; font-size: 0.85rem; font-weight: 500; display: flex; align-items: center;
    justify-content: center; gap: 6px;
  }
  .add-post-form button:disabled { opacity: 0.6; cursor: not-allowed; }
  .form-error { color: #dc2626; font-size: 0.78rem; margin: 2px 0 0; }

  .post-list { display: flex; flex-direction: column; gap: 12px; }
  .post-card { background: #fff; border: 1px solid #e2e8f0; border-radius: 12px; padding: 14px 16px; }
  .post-card .post-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
  .post-card h4 { margin: 0; font-size: 0.92rem; font-weight: 600; }
  .post-card .tag { font-size: 0.7rem; background: #eef2ff; color: #4f46e5; padding: 2px 9px; border-radius: 999px; white-space: nowrap; }
  .post-card p { color: #475569; font-size: 0.85rem; margin: 6px 0 10px; }
  .post-card .actions { display: flex; gap: 8px; }
  .post-card button {
    border: 1px solid #cbd5e1; background: #fff; border-radius: 7px; padding: 4px 10px;
    cursor: pointer; font-size: 0.78rem; display: flex; align-items: center; gap: 4px;
  }
  .post-card button:hover { background: #f8fafc; }
  .post-card button.danger { color: #dc2626; border-color: #fecaca; }
  .post-card button.danger:hover { background: #fef2f2; }

  .muted { color: #94a3b8; font-size: 0.85rem; }
  .spin {
    display: inline-block; width: 12px; height: 12px; border: 2px solid #c7d2fe;
    border-top-color: #4f46e5; border-radius: 50%; animation: spin 0.7s linear infinite;
  }
  .muted .spin { border-top-color: #94a3b8; border-color: #e2e8f0; }
  @keyframes spin { to { transform: rotate(360deg); } }

  .note {
    margin-top: 24px; font-size: 0.75rem; color: #94a3b8; border-top: 1px solid #e2e8f0;
    padding-top: 12px; line-height: 1.5;
  }
</style>
</head>
<body>
  <div class="app">
    <div class="header"><span class="dot"></span><h1>Posts &amp; Platform State</h1></div>
    <p class="subtitle">Redux Toolkit preview — normalized state, async thunks, no server needed.</p>

    <div class="chips" id="platformChips"></div>

    <div class="layout">
      <div class="card">
        <p class="form-title">New Post</p>
        <form class="add-post-form" id="addPostForm">
          <input id="titleInput" placeholder="Title" />
          <textarea id="bodyInput" placeholder="Body"></textarea>
          <select id="platformSelect"></select>
          <button type="submit" id="addPostBtn">Add Post</button>
          <p class="form-error" id="formError" style="display:none;"></p>
        </form>
      </div>

      <div class="post-list" id="postList"></div>
    </div>

    <p class="note">
      This is a self-contained, dependency-free preview (plain JS, no build step) that mirrors
      the action names and normalized (<code>ids[] + entities{}</code>) state shape of the real
      Redux Toolkit store — <code>fetchPosts</code>, <code>addNewPost</code>, <code>removePost</code>,
      and <code>postLiked</code> all dispatch through the same reducer pattern used in
      <code>postsSlice.js</code> / <code>platformSlice.js</code>.
    </p>
  </div>

<script>
// ─────────────────────────────────────────────────────────────────
// Same state shape + action types as the real Redux Toolkit store.
// No React/Redux dependency here — plain JS reducer + DOM rendering,
// so this file opens directly in any browser with a double-click.
// ─────────────────────────────────────────────────────────────────

const initialPlatforms = [
  { id: 'web', name: 'Web', activeUsers: 12500 },
  { id: 'ios', name: 'iOS', activeUsers: 8300 },
  { id: 'android', name: 'Android', activeUsers: 15100 },
];

const initialPosts = [
  { id: '3', title: 'Async Thunks in Practice', body: 'createAsyncThunk handles the pending/fulfilled/rejected lifecycle.', platformId: 'android', likes: 20 },
  { id: '2', title: 'Normalizing State Shape', body: 'Store collections keyed by id, not as nested arrays.', platformId: 'ios', likes: 7 },
  { id: '1', title: 'Getting Started with Redux Toolkit', body: 'RTK removes most of the boilerplate that plain Redux needs.', platformId: 'web', likes: 12 },
];

function normalize(arr) {
  return { ids: arr.map(x => x.id), entities: Object.fromEntries(arr.map(x => [x.id, x])) };
}

let state = {
  posts: { ...normalize(initialPosts), status: 'idle', createStatus: 'idle', createError: null },
  platform: { ...normalize(initialPlatforms), selectedPlatformId: 'all' },
};

let nextId = 4;

function reducer(state, action) {
  switch (action.type) {
    case 'posts/fetchPosts/pending':
      return { ...state, posts: { ...state.posts, status: 'loading' } };
    case 'posts/fetchPosts/fulfilled':
      return { ...state, posts: { ...state.posts, status: 'succeeded' } };

    case 'posts/addNewPost/pending':
      return { ...state, posts: { ...state.posts, createStatus: 'loading', createError: null } };
    case 'posts/addNewPost/rejected':
      return { ...state, posts: { ...state.posts, createStatus: 'failed', createError: action.payload } };
    case 'posts/addNewPost/fulfilled': {
      const post = action.payload;
      return {
        ...state,
        posts: {
          ...state.posts,
          createStatus: 'succeeded',
          ids: [post.id, ...state.posts.ids],
          entities: { ...state.posts.entities, [post.id]: post },
        },
      };
    }
    case 'posts/removePost/fulfilled': {
      const id = action.payload;
      const entities = { ...state.posts.entities };
      delete entities[id];
      return { ...state, posts: { ...state.posts, ids: state.posts.ids.filter(x => x !== id), entities } };
    }
    case 'posts/postLiked': {
      const post = state.posts.entities[action.payload];
      if (!post) return state;
      return {
        ...state,
        posts: { ...state.posts, entities: { ...state.posts.entities, [post.id]: { ...post, likes: post.likes + 1 } } },
      };
    }
    case 'platform/platformSelected':
      return { ...state, platform: { ...state.platform, selectedPlatformId: action.payload } };
    default:
      return state;
  }
}

function dispatch(action) {
  state = reducer(state, action);
  render();
}

// Selectors
const selectAllPosts = s => s.posts.ids.map(id => s.posts.entities[id]);
const selectAllPlatforms = s => s.platform.ids.map(id => s.platform.entities[id]);

// ---- Rendering ----

function render() {
  renderChips();
  renderForm();
  renderPosts();
}

function renderChips() {
  const platforms = selectAllPlatforms(state);
  const { selectedPlatformId } = state.platform;
  const container = document.getElementById('platformChips');
  container.innerHTML = '';

  const allChip = document.createElement('button');
  allChip.className = 'chip' + (selectedPlatformId === 'all' ? ' active' : '');
  allChip.textContent = 'All';
  allChip.onclick = () => dispatch({ type: 'platform/platformSelected', payload: 'all' });
  container.appendChild(allChip);

  platforms.forEach(p => {
    const chip = document.createElement('button');
    chip.className = 'chip' + (selectedPlatformId === p.id ? ' active' : '');
    chip.textContent = p.name;
    chip.title = p.activeUsers.toLocaleString() + ' active users';
    chip.onclick = () => dispatch({ type: 'platform/platformSelected', payload: p.id });
    container.appendChild(chip);
  });
}

function renderForm() {
  const select = document.getElementById('platformSelect');
  const currentValue = select.value;
  select.innerHTML = '';
  selectAllPlatforms(state).forEach(p => {
    const opt = document.createElement('option');
    opt.value = p.id;
    opt.textContent = p.name;
    select.appendChild(opt);
  });
  if (currentValue) select.value = currentValue;

  const btn = document.getElementById('addPostBtn');
  const loading = state.posts.createStatus === 'loading';
  btn.disabled = loading;
  btn.innerHTML = loading ? '<span class="spin"></span> Posting…' : 'Add Post';

  const errEl = document.getElementById('formError');
  if (state.posts.createError) {
    errEl.style.display = 'block';
    errEl.textContent = state.posts.createError;
  } else {
    errEl.style.display = 'none';
  }
}

function renderPosts() {
  const container = document.getElementById('postList');
  container.innerHTML = '';

  if (state.posts.status === 'loading') {
    container.innerHTML = '<p class="muted"><span class="spin"></span> Loading posts…</p>';
    return;
  }

  const { selectedPlatformId } = state.platform;
  const posts = selectAllPosts(state).filter(
    p => selectedPlatformId === 'all' || p.platformId === selectedPlatformId
  );

  if (posts.length === 0) {
    container.innerHTML = '<p class="muted">No posts for this platform yet.</p>';
    return;
  }

  posts.forEach(post => {
    const platform = state.platform.entities[post.platformId];
    const card = document.createElement('article');
    card.className = 'post-card';
    card.innerHTML = `
      <div class="post-head">
        <h4></h4>
        <span class="tag"></span>
      </div>
      <p></p>
      <div class="actions">
        <button class="like-btn">👍 <span></span></button>
        <button class="danger del-btn">🗑 Delete</button>
      </div>
    `;
    card.querySelector('h4').textContent = post.title;
    card.querySelector('.tag').textContent = platform ? platform.name : post.platformId;
    card.querySelector('p').textContent = post.body;
    card.querySelector('.like-btn span').textContent = post.likes;
    card.querySelector('.like-btn').onclick = () => dispatch({ type: 'posts/postLiked', payload: post.id });
    card.querySelector('.del-btn').onclick = () => dispatch({ type: 'posts/removePost/fulfilled', payload: post.id });
    container.appendChild(card);
  });
}

// ---- Form submit: simulates the addNewPost async thunk ----

document.getElementById('addPostForm').addEventListener('submit', function (e) {
  e.preventDefault();
  const titleInput = document.getElementById('titleInput');
  const bodyInput = document.getElementById('bodyInput');
  const platformSelect = document.getElementById('platformSelect');
  const title = titleInput.value;
  const body = bodyInput.value;
  const platformId = platformSelect.value;

  dispatch({ type: 'posts/addNewPost/pending' });
  setTimeout(() => {
    if (!title.trim()) {
      dispatch({ type: 'posts/addNewPost/rejected', payload: 'Post title cannot be empty' });
      return;
    }
    const newPost = { id: String(nextId++), title, body, platformId, likes: 0 };
    dispatch({ type: 'posts/addNewPost/fulfilled', payload: newPost });
    titleInput.value = '';
    bodyInput.value = '';
  }, 500);
});

// ---- Initial "fetchPosts" thunk simulation on load ----

dispatch({ type: 'posts/fetchPosts/pending' });
setTimeout(() => dispatch({ type: 'posts/fetchPosts/fulfilled' }), 500);
</script>
</body>
</html>
