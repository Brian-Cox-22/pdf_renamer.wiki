Welcome to the pdf_renamer wiki!

## # ## ## Here's the plan/goal:

Right now, when I download papers as PDF's, then all go into a folder called "pdfs_of_papers". Some of these PDFS I'll read immediately, some of them I want to save for later. Often, I download batches of papers at at time as I go through the bibliography of papers or through a bunch of google scholar results. When that happens, I often get files that have long strings of numbers and characters as the title. I try to rename them to the author-date-title, but I often don't get it quite right. The goal here is to create an automated task to go though, check if the PDF is named according to the title (escaping any non-permitted characters), and if not, then renaming the file so that it does.

It is worth nothing that right now, this is being developed for my primary windows laptop. A future version for unix-based operating systems would also be a good idea (for my desktop, homelab, etc.)

## Once that largely works:

Papers that I have read (should) go into a database of read papers in my Obsidian. Obsidian has an API that I'm hoping will expose this database, which would let me check if the (newly renamed) PDFs have been read. If so, stick them in a sub-directory ("read papers"), and if not, stick them in a different one ("to_read"). This should also help me keep track of when I download new papers — it creates an inbox in the pdfs_of_papers folder. I already have a "read papers" folder, so I want to make sure that I'm not dumping out the results of that folder. hopefully I can also use the tags from my "read papers" database to group the pdfs by topic (not sure what that would look like yet — maybe that's where a web view like research rabbit would help?).

Order of operations:
- How do I add a cron job or otherwise automate a task to happen daily?

- Find a library for interacting with PDFS in python

some pseudocode
```Python

# imagine I have a pdf library here that lets me work with pdfs nicely
# I want the contents of a directory as a list - lets call that list papers


def title(path_to_directory):
'''
If I take a path (for example .\pdfs_of_papers, then the files will be .\pdfs_of_papers\617898t1.pdf
'''
papers = [] # pdfs of all the papers (both named and unnamed)

for paper in papers:
    # need to check if the "paper" if actually a directory. If so, probably make a recursive call to traverse the file structure
    if type(file) == directory:
       

   if type(file) == pdf:
        # need to normalize the pdf here and append the correct filename?
        title = paper.title
        author = paper.authors
        publication_date = paper.date




