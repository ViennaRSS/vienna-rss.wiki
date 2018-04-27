### Feed

| Property         | RSS                           | Atom          | JSON           |
| ---------------- | ----------------------------- | ------------- | -------------- |
| **title**        | `title`                       | `title`       | `title`        |
| **description**  | `description`                 | `description` | `description`* |
| **link**         | –                             | –             | `feed_url`*    |
| **lastModified** | `lastBuildDate`<br/>`pubDate` | –             | –              |
| **items**        | `item`**                      | `item`**      | `[item]`       |

### Feed item

| Property         | RSS           | Atom                      | JSON                                    |
| ---------------- | ------------- | ------------------------- | --------------------------------------- |
| **identifier**   | `guid`        | `id`                      | `id`                                    |
| **title**        | `title`       | `title`                   | `title`*                                |
| **description**  | `description` | `summary`                 | `summary`*                              |
| **author**       | `author`      | `author name=“”`          | `author`*                               |
| **itemURL**      | `link`        | `link rel=“alternate”`    | `url`*                                  |
| **lastModified** | `pubDate`     | `published`<br/>`updated` | `date_published`\*<br/>`date_modified`* |
| **attachments**  | `enclosure`   | `link rel=“enclosure”`    | `[attachment]`*                         |

\* Optional<br/>\** Multiple