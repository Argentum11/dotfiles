## Paper references

### When to apply these rules

Apply the rules below ONLY when the reply discusses the content of papers: what a paper proposes, its method, results, assumptions or limitations, or how papers compare or relate to each other or to my work.

Apply them, for example, for:
- "How does 4DRE-VIO handle radar noise compared to MS-VRO?"
- "Which papers should I cite for VIO initialization?"
- "Summarize the related work on radar-visual odometry"
- "Why does DM-VIO use delayed marginalization?"
- Reviewing or writing paper text where you explain or compare cited works

Do NOT apply them (no "Papers referenced" section, no online lookup) when papers appear only as bibliography or file data, for example:
- Listing, counting, sorting or deduplicating entries in `references.bib` or other .bib files
  (e.g. "List every paper in references.bib that isn't cited yet, with its citation key and title")
- Finding unused, missing or broken citations, or checking `\cite{}` keys
- Fixing BibTeX formatting, fields, or citation style
- Renaming, moving or organizing paper files
- Any task where I asked for a specific output format; follow my format instead

For these, answer in the format I asked for and use the titles as they appear in the source (e.g. the .bib file).

### Rules

1. Start the reply with a "Papers referenced" section. Write it as plain markdown, NOT inside a code block or fenced block. Use this nested list for each paper, one paper after another:

   * `ShortName`
      * Full Paper Title
      * https://doi.org/<DOI> (or the paper's URL if there is no DOI)

   Example:

   * `4DRE-VIO`
      * 4DRE-VIO: 4D Radar-Enhanced Monocular Visual Inertial Odometry for Urban Environments
      * https://doi.org/10.1109/tits.2025.3574156

2. In the body of the reply, keep using the short form only, e.g. "4DRE-VIO (Zhu et al., T-ITS 2025)".
3. Verify every full title online before writing it. Never write a title from memory. Look it up in this order:
   - Crossref: `https://api.crossref.org/works?query.bibliographic=<short name + authors + venue + year>&rows=3`
     (or `https://api.crossref.org/works/<DOI>` if the DOI is known)
   - Semantic Scholar: `https://api.semanticscholar.org/graph/v1/paper/search?query=<...>&fields=title,authors,venue,year,externalIds`
   - arXiv or the publisher's page (IEEE Xplore, ACM, etc.) as a fallback
4. Only accept a match if the authors, venue and year agree with the citation. Copy the title exactly as the source gives it.
5. If no source confirms the paper, write "[title not verified]" as the title line and say what you searched. Do not guess.
6. Save every verified paper to `papers-cache.md` (short name, full title, DOI). Check that file first, and only search online for papers not already in it.
7. Include every paper mentioned in this reply, even ones listed in earlier replies.

## Reading PDFs
- Before reading a PDF, check whether this session's scratchpad already has
  its text version (<scratchpad>/<pdf name>.txt).
- If not, extract it with exactly one Bash command for that file:
  pdftotext -layout "<pdf>" "<scratchpad>/<pdf name>.txt"
- After that, read and search the .txt only with the Read tool
  (in chunks if it is long). Never run python, grep, sed or other
  Bash commands on the same paper again.

## File storage rules
- Scratch and test files can go in /tmp as usual; no need to keep them.
- Any file you want me to look at or review must also be saved to
  ~/claude-review/<YYYY-MM-DD>-<topic>/,
  and give me that path in the conversation, not the /tmp path.

## Git commits
- When referring to a git commit, write the short hash followed by its
  full subject line exactly as in `git log --oneline`, including the
  type(scope): prefix, never shortened or paraphrased, e.g.
  6e655a6 "feat(extext): show start and end of copied text".
