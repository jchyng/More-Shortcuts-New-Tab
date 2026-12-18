# Contributing to More Shortcuts New Tab

Thank you for your interest in contributing! This document provides guidelines for contributing to the project.

## 🎯 Ways to Contribute

- **Bug Reports**: Found an issue? [Open a bug report](https://github.com/FalconDevX/More-Shortcuts-New-Tab/issues/new?template=bug_report.md)
- **Feature Requests**: Have an idea? [Request a feature](https://github.com/FalconDevX/More-Shortcuts-New-Tab/issues/new?template=feature_request.md)
- **Code Contributions**: Submit a Pull Request with fixes or new features
- **Translations**: Add or improve language support
- **Documentation**: Improve README, wiki, or code comments
- **Testing**: Test on different browsers/OS and report compatibility

## 🚀 Getting Started

### Prerequisites
- Chrome/Chromium browser (v88+)
- Git
- Basic knowledge of HTML, CSS, JavaScript (ES6+)

### Development Setup

```bash
# 1. Fork the repository on GitHub

# 2. Clone your fork locally
git clone https://github.com/YOUR_USERNAME/More-Shortcuts-New-Tab.git
cd More-Shortcuts-New-Tab

# 3. Add upstream remote
git remote add upstream https://github.com/FalconDevX/More-Shortcuts-New-Tab.git

# 4. Create a feature branch
git checkout -b feature/your-feature-name

# 5. Load in Chrome for testing
#    - Open chrome://extensions/
#    - Enable "Developer mode"
#    - Click "Load unpacked" → select this folder
```

### Making Changes

1. **Keep changes focused** — one feature/fix per PR
2. **Follow existing code style** — no build step, vanilla ES6 modules
3. **Test thoroughly** — test in Chrome, Edge, and at least one other Chromium browser
4. **Update documentation** — README, comments, or locale files as needed
5. **Use conventional commits** — see [Commit Convention](#commit-convention)

## 🏗️ Code Structure & Guidelines

### Architecture
```
src/
├── newtab.html          # Main HTML + SEO meta + JSON-LD
├── styles.css           # All styling (CSS variables for theming)
├── js/
│   ├── main.js          # Entry point, i18n, global listeners
│   ├── prefs.js         # Preferences (chrome.storage.sync + local mirror)
│   ├── theme.js         # Theme handling (system/light/dark)
│   ├── customize.js     # Customize panel, wallpaper, app launchers
│   ├── shortcuts.js     # Grid rendering, pagination
│   ├── storage.js       # Shortcuts persistence (chrome.storage.sync)
│   ├── favicons.js      # Favicon fetching, caching, fallbacks
│   ├── dragdrop.js      # FLIP animation drag & drop
│   ├── search.js        # Search bar, suggestions, AI/Lens
│   ├── clock.js         # Digital clock + date
│   ├── modal.js         # Add/edit shortcut dialog
│   ├── chromeImport.js  # Chrome Preferences parser
│   └── i18n.js          # Chrome i18n wrapper
└── fonts/               # Inter Variable + Material Icons WOFF2
```

### Coding Standards

- **ES6 Modules**: Use `import`/`export` (scripts loaded as modules in HTML)
- **CSS Variables**: All theming via CSS custom properties (`--color-*`, `--spacing-*`)
- **No External Dependencies**: All assets bundled locally
- **Chrome APIs**: Use `chrome.storage.sync` for user data, `chrome.storage.local` for large data (wallpapers)
- **Error Handling**: Graceful degradation, user-friendly error messages
- **Accessibility**: Semantic HTML, ARIA labels, keyboard navigation, focus management
- **Performance**: Lazy-load non-critical resources, debounce search suggestions

### Adding a New Feature

1. Create a new module in `src/js/` if it's substantial
2. Import in `newtab.html` (maintain load order: dependencies first)
3. Add i18n strings to `_locales/en/messages.json` first
4. Update other locale files (or mark for translation)
5. Add to README features table if user-facing

## 🌍 Translation Guidelines

### Adding a New Language

1. **Copy English base**:
   ```bash
   cp _locales/en/messages.json _locales/xx/messages.json
   ```
   (Use ISO 639-1 code, e.g., `pl` for Polish, `ar` for Arabic)

2. **Translate all `message` values** — keep `description` fields if present

3. **Add to language picker** in `src/newtab.html`:
   ```html
   <button type="button" role="option" data-value="xx">Native Name</button>
   ```

4. **Test** — set Chrome language to test auto-detection

### Translation Tips

- **Keep UI text concise** — buttons, labels have limited space
- **Use formal/polite tone** for Korean, Japanese, German
- **Technical terms**: Keep "Chrome", "URL", "JSON", "AI" untranslated
- **Placeholders**: Preserve `{count}`, `{variable}` syntax exactly
- **HTML in translations**: Allowed for `<code>`, `<b>`, but keep minimal

## 🐛 Bug Report Template

When filing a bug, please include:

1. **Browser & Version** (Chrome 120, Edge 119, etc.)
2. **OS** (Windows 11, macOS 14, Linux distro)
3. **Extension Version** (from chrome://extensions)
4. **Steps to Reproduce** (numbered, minimal)
5. **Expected Behavior**
6. **Actual Behavior**
7. **Screenshots/Recording** (if applicable)
8. **Console Errors** (DevTools → Console)

## ✨ Feature Request Template

1. **Problem Statement** — What user need does this solve?
2. **Proposed Solution** — How should it work?
3. **Alternatives Considered** — Other approaches?
4. **Mockups/Sketches** — Visual reference if UI change
5. **Impact** — Who benefits? Performance/privacy implications?

## 📝 Commit Convention

We use [Conventional Commits](https://www.conventionalcommits.org/):

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat: add folder support for shortcuts` |
| `fix` | Bug fix | `fix: prevent duplicate shortcut on import` |
| `docs` | Documentation | `docs: update README with AI Mode details` |
| `style` | Formatting | `style: fix indentation in customize.js` |
| `refactor` | Code restructuring | `refactor: extract favicon cache to separate module` |
| `perf` | Performance | `perf: debounce search suggestions 300ms` |
| `test` | Tests | `test: add unit tests for storage.js` |
| `chore` | Maintenance | `chore: update dependencies` |
| `i18n` | Translations | `i18n: add Polish translation` |

**Scope** (optional): `feat(shortcuts): ...`, `fix(search): ...`

## 🔍 Code Review Checklist

Before submitting PR, ensure:

- [ ] Code follows existing style and patterns
- [ ] No console.log/debugger left in production code
- [ ] All new strings added to `_locales/en/messages.json`
- [ ] Works in Chrome, Edge, and at least one other Chromium browser
- [ ] No new permissions added without justification
- [ ] Accessibility: keyboard nav, ARIA labels, focus management
- [ ] Performance: no memory leaks, efficient DOM updates
- [ ] Privacy: no new network requests, local-only storage
- [ ] Documentation updated (README, comments, locale files)

## 🧪 Testing Checklist

### Functional Testing
- [ ] Add/edit/delete shortcuts
- [ ] Drag & drop reordering (same page, cross-page)
- [ ] Pagination (arrows, dots, keyboard)
- [ ] Search: Google, suggestions, Enter key
- [ ] Image search (Lens button)
- [ ] AI Mode button
- [ ] Theme switching (system/light/dark)
- [ ] Accent color changes
- [ ] Wallpaper upload/URL/presets
- [ ] Wallpaper darkness slider
- [ ] Google Apps launcher (toggle, reorder, flyout)
- [ ] Microsoft Apps launcher (toggle, reorder, flyout)
- [ ] Clock (12/24hr, color presets)
- [ ] Export/Import shortcuts (JSON)
- [ ] Import from Chrome (Preferences file)
- [ ] Language switching (auto + manual)
- [ ] Keyboard shortcuts (/, arrows, Enter)

### Browser Testing
- [ ] Chrome (stable)
- [ ] Chrome (beta/dev/canary)
- [ ] Edge (stable)
- [ ] Brave
- [ ] Vivaldi
- [ ] Opera
- [ ] Chrome OS

### Edge Cases
- [ ] 30 shortcuts (max limit)
- [ ] Empty state (0 shortcuts)
- [ ] Very long URLs/names
- [ ] Corrupted storage data
- [ ] Missing favicons
- [ ] Network offline (search suggestions)
- [ ] Large wallpaper files (>5MB rejected)
- [ ] Invalid Chrome Preferences file
- [ ] Rapid theme switching
- [ ] Concurrent sync conflicts

## 📦 Release Process

Maintainers only:

1. **Update version** in `manifest.json`
2. **Update CHANGELOG** (if exists) or README
3. **Create git tag**: `git tag v2.1.21`
4. **Push tag**: `git push origin v2.1.21`
5. **GitHub Release**: Auto-triggered or manual with notes
6. **Chrome Web Store**: Upload ZIP from `git archive` or release assets
7. **Announce**: GitHub Discussions, social media

## 📜 License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).

## 🙋 Questions?

- Open a [Discussion](https://github.com/FalconDevX/More-Shortcuts-New-Tab/discussions)
- Check existing [Issues](https://github.com/FalconDevX/More-Shortcuts-New-Tab/issues)
- Review [Chrome Extensions Documentation](https://developer.chrome.com/docs/extensions/)

---

**Thank you for contributing!** 🎉