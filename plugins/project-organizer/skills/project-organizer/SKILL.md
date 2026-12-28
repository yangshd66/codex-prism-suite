---
name: project-organizer
description: Organize Codex desktop projects into named native sidebar sections or move existing projects between groups. Use when asked to classify, group, or reorganize projects, not for filesystem restructuring.
---
# Project Organizer

Use the Codex desktop app's existing project and sidebar management tools only.

## Supported hierarchy

Custom section → existing project → its chats. Custom sections themselves cannot be arbitrarily nested through the supported tools. Never fake additional levels by changing source paths, moving files, or altering ChatGPT/Codex project data or client internals.

## Workflow

1. Discover the running desktop app tools: list_projects, list_threads (mode=recent), create_sidebar_section, move_project_to_sidebar_section. Use the actual available tool names from the host. If not available, say so and guide the user to native sidebar controls instead; do not edit app state files or use a third-party patch.
2. Read project metadata (names and IDs only as needed) and current sidebar section IDs and itemKeys. Do not read chat contents or local source files.
3. Interpret the requested grouping. If user provided exact section names and project names, resolve exact matching IDs and proceed within that mapping. If project identity or desired grouping is ambiguous, present a concise proposed mapping and ask before moving anything.
4. Reuse an existing section by exact name, otherwise create it with create_sidebar_section. Verify its returned ID or refresh the section list. Move each specifically requested existing project with move_project_to_sidebar_section(projectId, sectionId). Never create duplicate projects to represent folders. Do not archive, delete, rename projects, change current working directories, move chats into another project, or alter built-in sections.
5. Read the sidebar metadata again and verify the intended project IDs appear in the target section. Report which succeeded or failed; if the host returns an error, stop for that project and do not claim success.
6. If requested to undo, move only the affected projects back to their original section ID (or null if previously ungrouped). Do not delete a newly created section unless explicitly requested; existing projects and chats are preserved.

## Examples

- “创建工作分组，把项目 A 和 B 放进去”
- “按客户或业务分类我的 Codex 项目，先给我预览，不要移动”
- “把项目 A 从工作分组移动到学习分组”

Do not claim a nested custom-section tree, new native sidebar component, or official endorsement. Do not run background tracking or send any data externally.
