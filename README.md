## Custom Post Type
* FAQ

## Custom Taxonomy
* Topic

## Shortcodes

* ucf-faq-list - lists the FAQ with topic headings or for a specific topic if topic attr is supplied.

  **Attributes**
  * layout - classic and collapse layouts provided (Athena Framework is required for the collapse layout)
  * title - title displayed within an H2 tag
  * topic - custom taxonomy
  * topic_element - HTML tag surrounding the topic. Default H2.
  * topic_class - CSS class added to the topic tag. Default h4.
  * question_element - HTML tag surrounding the question. Default H3.
  * question_class - CSS class added to the question tag. Default h6.
  * related_element - HTML tag surrounding the related FAQ title. Default H3.
  * related_class - CSS class added to the related FAQ title. Default h4.
  * show - If checked the answers will be visible and not collapsed.
  * tags - If tags are included questions with the same tag will show up as related questions.
  * order_by_sort_meta - Option to sort by metadata rather than by title.
  * footer_cta_text - Text displayed in the FAQ list's call-to-action button. Default "View All FAQs". Setting this to an empty value will prevent the button from being displayed.
  * footer_cta_url - URL that the FAQ list's call-to-action button will link to. Default "/faq/". Setting this to an empty value will prevent the button from being displayed.

* ucf-faq-topic-list - lists the FAQ topics.

  **Attributes**
  * layout - classic and card layout provided (Athena Framework is required for the card layout)
  * title - title displayed within an H2 tag
  * topic_element - HTML tag surrounding the topic. Default H2.
  * topic_class - CSS class added to the topic tag. Default h4.


