## Custom Post Type
* FAQ

## Custom Taxonomy
* Topic

## Shortcodes

* ucf-faq-list - lists the FAQ with topic headings or for specific Topic(s) if `topics` attribute is provided.

  **Attributes**
  * layout - classic and collapse layouts provided (Athena Framework is required for the collapse layout)
  * title - title displayed within an H2 tag
  * topics - one or more Topic term slugs (comma-separated) to filter results by.
  * tags - one or more Tag slugs (comma-separated) to filter results by.
  * related_tags - one or more Tag slugs (comma-separated) to filter related FAQs by.  At least one tag must be provided to display a Related FAQs section under the FAQ list.
  * topic_element - HTML tag surrounding the Topic name(s) when grouping by Topic is enabled. Default `h2`.
  * topic_class - CSS classes added to the Topic name(s) when grouping by Topic is enabled. Default `h4`.
  * question_element - HTML tag surrounding the question. Default `h3`.
  * question_class - CSS class added to the question tag.
  * related_element - HTML tag surrounding the Related FAQs title. Default `h3`.
  * related_class - CSS class added to the Related FAQs title. Default `h4`.
  * show - If set to `true`, the FAQ answers will be visible and not collapsed by default.  By default, answers are hidden.
  * group_by - Enables grouping of results by Topic.  Accepts either `topic` or an empty value; when empty, results will not be grouped.  Default `topic` (grouping by Topic is enabled by default).
  * order_by_sort_meta - If set to `true`, FAQs will be ordered by their "FAQ Question Sort Order" meta value, ascending, then by title ascending.  If set to `false`, no orderby rule will be applied to the results.  Default `true`.
  * footer_cta_text - Text displayed in the FAQ list's call-to-action button. Default "View All FAQs". Setting this to an empty value will prevent the button from being displayed.
  * footer_cta_url - URL that the FAQ list's call-to-action button will link to. Default "/faq/". Setting this to an empty value will prevent the button from being displayed.

* ucf-faq-topic-list - lists the FAQ topics.

  **Attributes**
  * layout - classic and card layout provided (Athena Framework is required for the card layout)
  * title - title displayed within an H2 tag
  * topic_element - HTML tag surrounding the topic. Default H2.
  * topic_class - CSS class added to the topic tag. Default h4.


