# SEO Content Guidelines Keploy

## AIO Optimization
- Writing content in a question-answer format so it gets pulled into AI summaries

## URL Structure
- **Length**: Less than 60 characters
- **Relevance**: Keep URLs short and readable.
- **Keywords**: Include exact primary keyword.
- **Check for duplicacy**: For topic clusters. No 2 URLs should be exactly the same.
- **Hyphens**: Use hyphens (-) to separate words with small casing (Using hyphens can make text look AI generated, so use them only where they are really needed)

## Page Titles
- **Length**: Keep under 60 characters.
- **H1 & Title**: Only one H1 & Title should be on the page, but different.
- **Keywords**: Include the primary keyword towards the beginning.
- **Uniqueness**: Ensure each page has a unique title and H1.
- **Clickbait**: The title must encourage the user to click.

## Blog/Hub Content Structure
- **Intro**: Short (not more than two paras, 5-6 lines each). Don't have a huge build-up. Simply highlight the problem statement in 3-4 lines and start with the solution. Intro should start with a hook, and the primary keyword should be used as early as possible so that the intent is clear at the beginning. Do not mention what this blog is about or repeat the table of contents.
- **Keyword**: Must be in 1st para/1st 10% of the introduction paragraph.
- Try to add comparison table and listicle if it's relevant to that topic.
- Use simple, easy vocabulary suitable for a 25-year-old developer group English. Write it in first person as story narration, but don't use analogies and distracting content. Keep SEO tricks in mind and adhere to this ruleset.
- Add reference of real companies' blog or their names to connect to examples in practice and success and failure cases. Don't use babysitting content.
- Use easy vocab, use shorter paragraphs for better indexing. Add bullet points and listicles to make the content LLM friendly.
- Readability should be good as per Yoast real-time content analysis: https://yoast.com/research/real-time-content-analysis/ ; Maintain the required % of transition words, check for use of consecutive sentences, and passive voice (use more active voice).
- Use inclusive and respectful language. Avoid offensive, biased, or judgmental words and phrases that could exclude or stereotype any individual or group.
- **Length**: Minimum 1500–2500 words
- **Quality and Credibility**: Accurate, Authoritative, Up-to-date, Complementary, Credible, Transparent, and Contextual. Add content guidelines for credibility.
  - For Bing, assessments consider site purpose, usability, authority factors like reputation, level of discourse, fact vs. opinion distinction, and content origination. For this, we have to build links on the brand name, which is already more than enough; more PR will help; we are already adding content guidelines, which will allow our credibility score.
  - For Bing, content nature doesn't typically affect rankings unless it's offensive or harmful, in which case it's downgraded or restricted.
- **Relevance**: The content should be relevant. (We are already doing this for Google)
  - For Bing, the relevance is determined by how well content matches search intent, including direct matches, semantic equivalents, and covering multiple potential intents.
- **Readability**: Keep the whole blog/hub content concise and concise. Refer to how [[BrowserStack writes its guides](https://www.browserstack.com/guide/regression-testing)](https://www.browserstack.com/guide/regression-testing).
  - For Bing, key ranking parameters include relevance, quality and credibility, user engagement, freshness (but balanced with the need for long-term relevance, and old content needs to be refreshed with new information), location, and language.
- **Guidelines**: Refer to the writing style of BrowserStack, TestSigma, and Katalon.
- Small paragraphs to increase readability, a paragraph must not be more than 4 lines

## Headings (H1, H2, H3, etc.)
- **Hierarchy**: Use only one H1/Title per page, followed by H2 and H3 for subheadings.
- **Keywords**: Include relevant keywords, especially in H1/Title and H2 tags.

## Image Optimization
- **GIFS/Images**: Avoid using GIFs. Use images only when necessary (Webp in hubs and webpages. PNG in blogs)
  - For Bing, key ranking parameters also include page load time. We already have page load time issues in the page experience, but that is not too much. Slow page load times are viewed negatively, impacting rankings.
- **File Size**: Compress images without losing quality.
- **File name**: The image filename should be a keyword.
- **Alt Tags**: Alt texts should have keywords/synonyms included in it, and descriptions should be accurate.
- **Title Tags**: Use descriptive title tags.
- **Size**: Image size should be less than 100 KB
- **Format**: Prefer WEBP format for images (hubs), PNG (blogs)
  - The image should be unique - If we directly download it from the internet, then it must be edited in Canva. One of the ways we can do it is to make a collage of 2 or more images.

## Keywords
- **Primary Keyword Density**: No ideal primary keyword density — match search intent over keyword density.
- **Secondary Keyword**: Use secondary keywords in headings and sub-headings whenever possible (do not forcefully insert in headings/content).
- **Tertiary Keyword**: 0.5-0.75%
- **LSI keyword**: LSI keywords are not optional; use relevant LSI keywords whenever possible to match search intent.
- Search volume - Greater than 400 searches per month, is considered to be an ideal search volume. Volume could range from 400-2000 searches per month for a given keyword.
- **Keyword Variation**: Aim for variations to make up around 0.5-1% of the total word count. Maintain a good readability of the keyword variations.

## Internal Linking
- **Keywords**: Try interlinking core/brand keywords + ones relevant to the topic.
- **Relevance**: Internally linked pages should be relevant to each other.
- **Anchor Text**: Use targeted anchor text.
- **Number**: The number of internal links in 1000 words should not be more than 5.

## External Links
- **Quality**: Link to reputable and relevant external sites (stats, research, collaborations-link exchange, image source (if not designed internally), relevant tweets.
- **Targeting**: Use target="_blank" for opening in new tabs.
- **Others**: External link anchor text should be generic and not target our keywords.
- **Anchor text**: The anchor text should be generic in nature and never be on the keyword we want to rank.

## Meta Descriptions
- **Length**: Aim for 150-160 characters.
- **Keywords**:
  - For Google, include targeted keywords.
  - Bing's algorithm does look at meta keywords in a page's source code, but they are not used for ranking. In short, Bing's algorithm uses them as a spam indicator. If the keywords listed in the "meta keyword" tag are not found in the page's content, it might penalize the page.
- **Relevance**: It should give a clear description of the page content.
- **Uniqueness**: Each page should have a unique meta description.
- **Clickbait**: Meta desc should encourage people to click.

## Meta Title
- Use Primary Keyword, preferably towards the beginning of the meta title.
- Character limit: ≤ 60 characters
- Keep search intent in mind while writing meta titles.
- Should not be an exact copy of competitors' meta titles.
- Meta titles should be unique for every page.

---

## Tools:
Use the following tools for a thorough overview of your chosen keyword.

- [[SEMrush](https://www.semrush.com/analytics/keywordoverview/?db=us)](https://www.semrush.com/analytics/keywordoverview/?db=us)
- [[Google Keyword Planner](https://ads.google.com/home/tools/keyword-planner/)](https://ads.google.com/home/tools/keyword-planner/)
- [[AnswerThePublic](https://answerthepublic.com/)](https://answerthepublic.com/)
- [[Ahrefs Keyword Explorer](https://ahrefs.com/keywords-explorer)](https://ahrefs.com/keywords-explorer)
- [[Keyword Surfer](https://surferseo.com/keyword-surfer/)](https://surferseo.com/keyword-surfer/)
- [[Clarity](https://clarity.microsoft.com/)](https://clarity.microsoft.com)
- [[Toolzap](https://toolszap.com/)](https://toolszap.com)
- [[Contentpace](https://contentpace.com/)](https://contentpace.com)
- [[Quillbot](https://quillbot.com/)](https://quillbot.com)
- [[ProSeoTool](https://proseotools.us/)](https://proseotools.us/)

Tools added by courtesy of [[@amaan-bhati](https://github.com/amaan-bhati/)](https://github.com/amaan-bhati/)

---


# Instagram Post Guidelines  

As part of the Writers Program, every blog must include an **Instagram carousel post**.  

## Design Requirements  
- **Dimensions:** `1080 × 1350 px` (Instagram portrait size)  
- **Slides per Post:** 4–7 slides (can be more if needed)  
- **Theme:** Dark mode (to match Keploy's Instagram aesthetic, you can take reference from this post: [[@keploy.io](https://www.instagram.com/p/DNx_EXA5jZy/?img_index=1)](https://www.instagram.com/p/DNx_EXA5jZy/?img_index=1)  )  
- **Fonts:** Use clean, modern fonts like:  
  - Helvetica (Regular/Bold)  
  - Poppins (Rounded)  
  - Roboto  
  - Open Sans  

### **Slide 1 (Cover)**  
- Blog topic/keyword as **title**  
- Bold, modern typography  
- Minimal clutter  

---

## Content Guidelines  
- **Keep it short & crisp**: 3–5 bullets per slide  
- **Tone:** Educational + engaging (not robotic or AI-generated)  
- **Structure suggestion:**  
  1. Intro / Definition (what/why)  
  2. Key Insights (2–3 slides)  
  3. Benefits / Examples  
  4. Outro / CTA (*Follow @Keploy for more!*)  

---

## Reusable Templates  
- Writers only need to **design one template once**.  
- For every new blog, reuse the template and just update the **content**.  
- The use of the same template is optional, you can create a template with a different design too but sticking to one design is preferable since it would be easier and faster for you to do so.
- Tools preferred: Canva / Figma, you can choose a tool of your choice too. 


---

## Recognition for Writers  
We want to **celebrate contributors**:  
- Every carousel will give **shoutouts** to the writer & creator  
- You can add your **photo (circular)** + **name + Instagram ID** on the post itself  
- We'll **tag / mention / or collaborate with you** on Instagram (your choice)  

---

The Instagram carousel is a **snackable version of your blog 🍿** — something engaging enough to bring readers to the full content!