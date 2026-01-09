1. **`res.render(view, data)`** renders a template file (such as EJS), injects the provided data into it, and sends the resulting HTML to the client.

2. **`<%= %>` vs `<%- %>`**:

   * `<%= %>` outputs data **escaped** (HTML characters like `<` become `&lt;`) for safety.
   * `<%- %>` outputs data **unescaped (raw HTML)**, so HTML tags will be rendered as-is.

3. **EJS template location**:
   Express looks for EJS templates in the **`views/`** folder by default (e.g., `views/index.ejs`).
