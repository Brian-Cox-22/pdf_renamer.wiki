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
```

#Some more thoughts:

I'm probably going to shamelessly take the checks on file and file type from the AI Agent course in Boot.dev that I did a while back

https://www.boot.dev/lessons/b9003ff6-65cb-4ebc-8be3-e239d3d36b6a

I feel like it would be a good idea to make sure that I don't accidentally stuff all of my files in the "not read" folder, so I'm going to adopt the approach of limiting the code to a "working directory"
from Boot.dev: "The key idea is that the directory parameter will be treated as a relative path within the working_directory. We'll allow the LLM agent to specify which directory it wants to scan, but the working_directory will be set by us. This means we can limit the scope of directories and files that the LLM is able to view." (but without a LLM in this case)(although I could see a use case for a LLM in the future for sorting). I can probably assume that I'm setting the directory in whichever script runs the timing too (so that everything is neat and tidy).

So the directory comes in as a relative path
from that project:
```Python
import os

def get_files_info(working_directory, directory="."):
    '''
   Directory treated as local path within working_directory
   Used to limit scope of what LLM can see
    '''
    
    working_path = os.path.abspath(working_directory)
    target_dir = os.path.normpath(os.path.join(working_path, directory))
    valid_target_dir = os.path.commonpath([working_path, target_dir]) == working_path

    if not valid_target_dir:
        return f'Error: Cannot list "{directory}" as it is outside the permitted working directory'
    
    # check if is a directory that exists
    if not os.path.isdir(target_dir):
        return f'Error: "{directory}" is not a directory'
    
    # directory_as_list = target_dir[1:].split('/')
    string_list = []
    for item in os.listdir(target_dir):
        full_path = os.path.join(target_dir, item)
        
        try:
            size = os.path.getsize(full_path)
        except:
            return f"Error: could not get {item} size"
        
        try:
            is_dir = os.path.isdir(full_path)
        except:
            return f"Error: could not check if {item} is a directory"
        
        string = f"- {item}: file_size={size} bytes, is_dir={is_dir}"
        string_list.append(string)
    return "\n".join(string_list)
```
Not all of that is relevent, but ~2/3 is reusable so that's nice


It looks like pypdf will probably work for me - I will probably use the version with image support in case I have a future use for that

I need the PdfReader object, and I know that many of these pdfs would fail the "strict = true" requirement, so I have to deal with that.

The information I want is going to be in the PDF metadata (when it's present): https://pypdf.readthedocs.io/en/latest/user/metadata.html
IF it isn't present, then I'm going to need to get it from the body of the text. To do that, I need to first make sure that the text is OCR'd. I can use the PdfReader object to try getting text. IF that fails, then run an OCR library on the PDF. How to get from that to a reliable author, date, title I haven't figured out yet.
