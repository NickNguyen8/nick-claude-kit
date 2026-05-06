---
# No paths — loads every session
---
# Naming (Universal)

## Names Must Be Searchable
Prefer `user_repository` over `urepo`. grep must find it.

## Reveal Intent, Not Type
```
# Bad: type in name
user_list, str_name, int_count

# Good: intent in name
active_users, display_name, retry_count
```

## Booleans: is_ / has_ / can_ Prefix
`is_authenticated`, `has_permission`, `can_retry` — readable in conditionals.

## Functions: Verb + Noun
`get_user`, `create_order`, `validate_email`, `send_notification`.

## Avoid Filler Words
`Manager`, `Handler`, `Helper`, `Util`, `Service` alone are meaningless. Be specific: `UserAuthService`, `ImageResizeHelper`.

## Consistent Vocabulary
Pick one word per concept and stick to it across the codebase. Don't mix `fetch`/`get`/`retrieve` or `user`/`account`/`member`.

## Length Proportional to Scope
Loop variable: `i` is fine. Module-level function: full descriptive name.

## Language-Specific Casing
See `languages/` for PascalCase/camelCase/snake_case conventions per language.
