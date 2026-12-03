# blog-assets

Static image & diagram hosting for Blogger / StackEdit via GitHub + jsDelivr CDN.

## Folder Structure

```text
blog-assets/
├── common/                 # Shared assets across posts (avatars, icons, default OG)
├── captures/               # Optional: auto-uploaded screenshots (e.g. PicGo: YYYY/MM/)
└── posts/
    └── YYYY/
        └── MM-post-slug/   # Post-specific assets
```

## jsDelivr CDN URL Format

```markdown
![alt text](https://cdn.jsdelivr.net/gh/liaochihung/blog-assets@main/posts/2026/12-post-slug/01-diagram.webp)
```

## Conventions

- **Filenames**: Lowercase `kebab-case`, ASCII only (no spaces or non-ASCII characters).
- **Order**: Prefix post images with `01-`, `02-`, etc., or use clear descriptive names.
- **Format**: Prefer `.webp`, compressed `.png`, or `.svg`. Do **not** use Git LFS (jsDelivr serves LFS pointers instead of images).
- **Cache busting**: jsDelivr caches `@main` aggressively. Never overwrite an existing filename in-place—bump the suffix (`-v2.webp`) or purge via `https://purge.jsdelivr.net/gh/liaochihung/blog-assets@main/...`.
