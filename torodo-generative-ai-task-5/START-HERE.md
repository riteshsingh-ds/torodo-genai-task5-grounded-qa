# Start here: Task 5, Grounded Q&A Assistant with Citations

This is all you need for your certificate. `README.md` describes the full version. It is optional, for those who want to do more.

## Steps

1. **Read the notices.** Read assistant_rules.md and 10 files in the notices folder. Some notices are old, withdrawn or only a plan. These may not be used for an answer.
2. **Make a table.** List your 10 notices: number, subject, start date, end date, and valid or not valid today.
3. **Build a search.** In Google Colab, use TfidfVectorizer to find the notice that fits a question best. Search only in valid notices.
4. **Answer with the source.** Print the best notice with its number and the sentence that answers the question.
5. **Learn to say no.** If the best match is weak, the answer must be "I do not know". Choose a limit and test it with two questions that no notice answers.
6. **Test 10 questions.** Write 10 questions a passenger could ask. For each one: right notice, wrong notice, or rightly "I do not know".
7. **Add a language model.** Give the notice and the question to a free AI tool and ask for a short answer with the notice number. Compare it with your own answer for three questions.
8. **Write a short report.** In 8 to 12 sentences: how many were right, what went wrong, and how should notices be written so that a computer finds them?

## What you submit

- A link to your Colab notebook, with the 10 questions visible
- Your report, in the same place

Write this title at the top of your work: **Task 5: Grounded Q&A Assistant with Citations**

Paste one link that opens without signing in into Task 5 on your Torodo dashboard. More links go into the note for your reviewer.

## What your reviewer looks for

- Old and withdrawn notices are never used.
- Every answer shows the number of its notice.
- Two questions without an answer get "I do not know".
