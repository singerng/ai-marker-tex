When I write a paper, I expect that *all text in the final version is human-written*.

Thus, I make the following requirement:
Anytime you substantively edit one of my LaTeX files,
    surround the edits in \begin{AItext} and \end{AItext} (for entire sentences)
    or \AI{} (for inline changes).

The purpose of the preceding convention is to ensure that I keep track of
all changes that are made to the text by you (the AI agent).
Hence, when I ask you to make changes, I expect that you change as little of the human-written text as possible;
on the other hand, when you do make changes to human-written text,
only mark the sections that you've actually changed (so that I don't have to also look over unchanged stuff).
