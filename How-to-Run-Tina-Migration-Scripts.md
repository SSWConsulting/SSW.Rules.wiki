If the tina/main branch has been deleted, follow these steps to create a new one and set it up properly:


1. **Create a New Branch from `main`**  
   > Do **not** convert or rename anything yet — the scripts will handle this for you.
2. **Move the "global" and "megamenu" folders from the "tina" folder to the root directory.**  
3. **Rename Markdown (.md) files to MDX (.mdx)**  
   - The script below will rename all category and rule files from `.md` to `.mdx`
   - It will also move the `/rules` folder to `/public/uploads`, which ensures that the static content is accessible to Tina
   - All Git history will be preserved after the renaming
     ```bash
     bash ./scripts/tina-migration/rename-md-to-mdx.sh
     ```
   > **⚠️ Commit your changes at this step to make sure Git records the rename history correctly**

4. **Update Main Category Frontmatter**  
   - In the terminal, run the following script:  
     ```bash
     python scripts/tina-migration/modify-main-category-frontmatter.py
     ```  
   - This script updates the frontmatter of the main category file (top categories order on the home page).

5. **Update Top Categories Frontmatter**  
   - In the terminal, run the following script:  
     ```bash
     python scripts/tina-migration/modify-top-categories-frontmatter.py
     ```  
   - This script updates the frontmatter for all top-level category files.

6. **Update Sub-Categories Frontmatter**  
   - Run the following script:  
     ```bash
     python scripts/tina-migration/modify-sub-categories-frontmatter.py
     ```  
   - This updates the frontmatter for all sub-category files.


7. **Convert Rule Files to MDX**  
   - Run the following script:  
     ```bash
     python scripts/tina-migration/convert-rule-md-to-mdx.py
     ```  
   - This converts all rule files from `.md` format to `.mdx`.


8. **Fix `<br>` Tags in Rule Tables**  
Some rule tables have `<br>` or `<br />` tags, which break MDX rendering in Tina. TinaCMS doesn’t support multiline table cells yet (see [Tina Docs](https://tina.io/docs/reference/types/rich-text#line-breaks)). Therefore, as per the discussion in [1839](https://github.com/SSWConsulting/SSW.Rules/issues/1839) and [#1856](https://github.com/SSWConsulting/SSW.Rules/issues/1856), we’re currently just replacing those line break tags with semicolons (`;`) manually.


9. **Generate `rule-to-categories.json` and `category-uri-title-map.json`**  
   - These files are needed for Tina to correctly map rules to categories and resolve category titles.  
   - Run the following script to generate them:  
     ```bash
     python scripts/tina-migration/build-rule-category-map.py
     ```
10. **Migrate Rule History**  
   - Before running this step, make sure you've downloaded the latest `history.json` from https://www.ssw.com.au/rules/history.json
 and replaced the file in your local repository
   - Run the following script:  
     ```bash
     python scripts/tina-migration/migrate-history.py
     ```  
   - This migrates the history data stored in `history.json` into each rule's frontmatter
11. **Update Related Rules**  
   - Run the following script:  
     ```bash
     python scripts/tina-migration/fix-related-slugs.py
     ```  
   - This updates the related rule paths in each rule's frontmatter

