---
title: Writing Instructions
redirect_from:
  - /documentation/markdown/
  - /documentation/mustache-tag-replacement/
  - /documentation/challenge-instructions-templating/
---

{% raw %}

Instructions are the most important part of any challenge. They tell mappers what problems to look for and how to fix them. Good instructions help make sure edits from MapRoulette are useful and improve OpenStreetMap; poor instructions can create further problems and waste the effort of others who will need to clean up or revert the bad edits.

## What to put in the instructions

Instructions should clearly and concisely tell the mapper what needs checking, how to fix it if it's wrong, and when to choose alternate resolutions like _Not an Issue_ or _Can't Complete_.

Above all, **instructions should help mappers use their own judgement when completing tasks**. MapRoulette is not just automated editing with extra steps. The point is to have a human in the loop: reviewing each potential problem, deciding whether it needs fixing, and and choosing the right way to fix it. The instructions should teach mappers what to look for and what actions might be appropriate to take, so they can effectively decide how best to complete each task.

### Example

Here are instructions from a [challenge](https://maproulette.org/challenge/49104) which asks mappers to check and fix OSM elements which appear to be [natural arches](https://en.wikipedia.org/wiki/Natural_arch) that are mistagged.

> The POIs in this challenge are tagged `tourism=attraction` or `natural=rock`, and have the word "Arch" in their name. Most of them are likely [natural rock arches](https://en.wikipedia.org/wiki/Natural_arch) (also called natural bridges). The [OSM tag `natural=arch`](https://wiki.openstreetmap.org/wiki/Tag:natural%3Darch) is used to describe these features.
> 
> Please check if the POI in each task is a natural rock bridge. You may be able to tell from satellite imagery, or by doing an [internet search for the arch's name](<https://www.google.com/search?utm=2&q={{name}} utah>).
> - If the feature is in fact a natural arch, add the tag `natural=arch` to it (replacing `natural=rock` if it is present). If the arch's `name` is just "Arch", delete the name (it adds no information). Then mark the task as "I fixed it".
> - If the feature is not a natural arch, mark the task as "Not an issue".
> - If you can't determine whether `natural=arch` is appropriate for the feature, mark the task as "Can't complete".

This is a simple challenge, so the instructions are pretty brief; more complex challenges may benefit from longer instructions with examples, images, an "FAQ", etc.

## Markdown

The description and instructions can use [Markdown](https://commonmark.org/help/) for formatting.

## Templates

Instructions and changeset comments can include values from each task's [properties](/documentation/task-files/#properties). Put the property's name in double curly braces, and MapRoulette replaces it with that task's value. If a task's feature has `"name": "East 3rd Street"`, then:

```
Check that {{name}} has the right speed limit.
```

shows as "Check that East 3rd Street has the right speed limit." If a task doesn't have the property, the value will be blank.

{% endraw %}
