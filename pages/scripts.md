---
layout: default
title: Scripts
permalink: /scripts

post-xcode-tokens: /blog/2026/09/30/optimizing-claude-code-s-xcode-build-token-usage
---

# Scripts

A collection of scripts I use when working with my open-source projects. See [this page]({{page.post-xcode-tokens}}) for a build hook that saves Claude Code tokens when building Xcode.

## Git Diff

This `diff` script can be used to list all nested folders with unpushed changes:

```bash
#!/bin/bash

for dir in */; do
  if [ -d "$dir/.git" ]; then
    changes=()

    if [ -n "$(git -C "$dir" status --porcelain)" ]; then
      changes+=("uncommitted")
    fi

    # Commits on any local branch that don't exist on any remote
    if [ -n "$(git -C "$dir" log --branches --not --remotes --oneline)" ]; then
      changes+=("unpushed")
    fi

    if [ ${#changes[@]} -gt 0 ]; then
      echo "${dir%/}: ${changes[*]}"
    fi
  fi
done
```

## Git Update

This `update` script can be used to git update all nested folders:

```bash
#!/bin/bash

for dir in */; do
  if [ -d "$dir/.git" ]; then
    echo "Pulling $dir..."
    git -C "$dir" pull
  fi
done
```

## Open-Source (HTTPS)

This script clones all my open-source projects using HTTPS. It skips any that are already cloned.

```
{% for proj in site.data.open-source %}git clone {{proj.url}}; \
{% endfor %}
```

## Open-Source (SSH)

This script clones all my open-source projects using SSH. It skips any that are already cloned.

```
{% for proj in site.data.open-source %}git clone {{proj.url | replace: "https://github.com/", "git@github.com:" | append: ".git"}}; \
{% endfor %}
```

## Private Repos

These repos are private and require that you first register your SSH key with the Kankoda company.

### Websites

```
{% for web in site.data.websites %}git clone {{web.github}} {{web.name}}; \
{% endfor %}
```

### Apps

```
{% for app in site.data.apps %}git clone {{app.github}} {{app.name | remove: " "}}; \
{% endfor %}
```

### SDKs

```
{% for sdk in site.data.sdks %}mkdir -p {{sdk.name}} && cd {{sdk.name}}; \
{% for repo in sdk.repos %}git clone {{repo.github}} {{repo.name}}; \
{% endfor %}cd ..; \
{% unless forloop.last %}\
{% endunless %}{% endfor %}
```