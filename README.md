## Custom Post Type
* FAQ

## Custom Taxonomy
* Topic

## Shortcodes

### `[ucf-faq-list]`
Lists FAQs, filtered by provided options and grouped by Topic (optional).

#### Attributes

<table>
    <thead>
        <th>Name</th>
        <th>Description</th>
        <th>Default</th>
    </thead>
    <tbody>
        <tr>
            <td>layout</td>
            <td>
                Name of the registered layout to display the list with.
                <br><br>
                Options:
                <ul>
                    <li><code>classic</code></li>
                </ul>
            </td>
            <td><code>classic</code></td>
        </tr>
        <tr>
            <td>title</td>
            <td>Title text displayed above the FAQ list.  Set to an empty value to omit the title.</td>
            <td></td>
        </tr>
        <tr>
            <td>topics</td>
            <td>One or more Topic term slugs (comma-separated) to filter results by.</td>
            <td></td>
        </tr>
        <tr>
            <td>tags</td>
            <td>one or more Tag slugs (comma-separated) to filter results by.</td>
            <td></td>
        </tr>
        <tr>
            <td>related_tags</td>
            <td>One or more Tag slugs (comma-separated) to filter related FAQs by.  At least one tag must be provided to display a Related FAQs section under the FAQ list.</td>
            <td></td>
        </tr>
        <tr>
            <td>topic_element</td>
            <td>HTML tag surrounding the Topic name(s) when grouping by Topic is enabled.</td>
            <td><code>h2</code></td>
        </tr>
        <tr>
            <td>topic_class</td>
            <td>CSS classes added to the Topic name(s) when grouping by Topic is enabled.</td>
            <td><code>h4</code></td>
        </tr>
        <tr>
            <td>question_element</td>
            <td>HTML tag surrounding each question.</td>
            <td><code>h3</code></td>
        </tr>
        <tr>
            <td>question_class</td>
            <td>CSS class added to the question tag.</td>
            <td></td>
        </tr>
        <tr>
            <td>related_element</td>
            <td>HTML tag surrounding the Related FAQs title.</td>
            <td><code>h3</code></td>
        </tr>
        <tr>
            <td>related_class</td>
            <td>CSS class added to the Related FAQs title.</td>
            <td><code>h4</code></td>
        </tr>
        <tr>
            <td>show</td>
            <td>If set to <code>true</code>, the FAQ answers will be visible and not collapsed by default.</td>
            <td>(empty; answers are hidden)</td>
        </tr>
        <tr>
            <td>group_by</td>
            <td>
                Enables grouping of results by Topic.
                <br><br>
                Accepted options:
                <ul>
                    <li><code>topic</code> (group by Topic)</li>
                    <li>(empty; results are not grouped)</li>
                </ul>
            </td>
            <td><code>topic</code></td>
        </tr>
        <tr>
            <td>order_by_sort_meta</td>
            <td>If set to <code>true</code>, FAQs will be ordered by their "FAQ Question Sort Order" meta value, ascending, then by title ascending.  If set to <code>false</code>, no orderby rule will be applied to the results.</td>
            <td><code>true</code></td>
        </tr>
        <tr>
            <td>footer_cta_text</td>
            <td>Text displayed in the FAQ list's call-to-action button.  Setting this to an empty value will prevent the button from being displayed.</td>
            <td>View All FAQs</td>
        </tr>
        <tr>
            <td>footer_cta_url</td>
            <td>URL that the FAQ list's call-to-action button will link to.  Setting this to an empty value will prevent the button from being displayed.</td>
            <td>/faq/</td>
        </tr>
    </tbody>
</table>


### `[ucf-faq-topic-list]`
Lists FAQ Topics.

#### Attributes
<table>
    <thead>
        <th>Name</th>
        <th>Description</th>
        <th>Default</th>
    </thead>
    <tbody>
        <tr>
            <td>layout</td>
            <td>
                Name of the registered layout to display the list with.
                <br><br>
                Options:
                <ul>
                    <li><code>classic</code></li>
                    <li><code>card</code> (requires Athena Framework)</li>
                </ul>
            </td>
            <td><code>classic</code></td>
        </tr>
        <tr>
            <td>title</td>
            <td>Title text to display above the topic list.  Set to an empty value to omit the title.</td>
            <td></td>
        </tr>
        <tr>
            <td>topic_element</td>
            <td>HTML tag surrounding each Topic.</td>
            <td><code>h2</code></td>
        </tr>
        <tr>
            <td>topic_class</td>
            <td>CSS class added to each Topic tag.</td>
            <td><code>h4</code></td>
        </tr>
    </tbody>
</table>
