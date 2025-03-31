Many users have found Tod beneficial to complete daily work. If you have a workflow that you use, please [let us know!](/CONTRIBUTE) your own workflows!

* For [weekly review](https://www.todoist.com/productivity-methods/weekly-review) and processing  (From Tod developer [@alanvardy](https://github.com/alanvardy/tod/issues/355) )


> As a general introduction, I really like Todoist because it has an API, an Apple watch app, and it never screws up syncing my tasks, so I feel like I can use it anywhere and depend on it.
> 
> I am optimizing for the best life I can, and want only to put tasks on my list that I WILL complete. There is no room for tasks that I might do someday, and I don't want to put more on there than I can do. The objective is not to just "get more done", the todo list serves me, I don't serve the todo list.
> 
> I have the usual grocery store list etc, but my primary projects for getting the day to day stuff done are `physical` and `digital`. Digital is anything I can get done in my office in front of the computer i.e. pay the rent (I usually schedule these for Friday and do them in a big block of time), and physical is everything else like "mow the lawn".
> 
> I throw tasks into my inbox as soon as the enter my head, and sort them out later / process them using the following bash script, it's aliased so that I run it with the command `processtod`


  ```elixir
  echo "" && \
  echo "=== EMPTYING INBOX ===" && \
  tod project empty --project inbox && \
  echo "" && \
  echo "=== SCHEDULING DIGITAL ===" && \
  tod list schedule --project digital && \
  echo "" && \
  echo "=== SCHEDULING PHYSICAL ===" && \
  tod list schedule --project physical && \
  echo "" && \
  echo "=== PRIORITIZING DIGITAL ===" && \
  tod list prioritize --project digital && \
  echo "" && \
  echo "=== PRIORITIZING PHYSICAL ===" && \
  tod list prioritize --project physical
  echo "" && \
  echo "=== PROCESSING DIGITAL ===" && \
  tod list process --project digital && \
  echo "" && \
  echo "=== PROCESSING PHYSICAL ===" && \
  tod list process --project physical $argv;
  ```

* For Regular Inboxing of all ideas and tasks (From Tod Contributor [@stacksjb](https://github.com/alanvardy/tod/issues/355#issuecomment-1564908707))

> My work flow largely follows the GTD workflow (see https://www.zenflowchart.com/guides/gtd-flowchart or https://facilethings.com/blog/en/basics-workflow). 
>
> At any given moment when something comes up, I add tasks and items that pop into my head inmmediately into Todoist Inbox as my primary digital 'catch all'. This is amazing for an ADHD [Multipotentialite](https://en.wikipedia.org/wiki/Multipotentiality#:~:text=A%20multipotentialite%20is%20someone%20with,of%20polymaths%20or%20Renaissance%20people.) brain where I constantly have ideas.
>
> This could happen any number of ways, but the key is that at any given moment, my single Inbox is available to me in less than three steps. This allows inboxing to happen naturally at any moment, anywhere, anytime, with near-zero resistance. 
>
>This involves multiple methods, such as the quickadd button on my phone, a voice assistant input, and my global hotkey that invokes this Tod command

* Inbox Everything

``` bash
tod task quick-add 
```

> Several times a week, I go through and process (categorize, prioritize, and label) tasks from the Inbox and projects into appropriate Contexts (with [Todoist Labels(https://www.todoist.com/productivity-methods/getting-things-done#:~:text=Contexts,an%20Internet%20connection.))

* To Empty Inbox:
```bash
tod project empty -p Inbox
```

* To label tasks (note the filter for "no label") in listed projects:
```bash
tod list label -f 'no label' -l Work -l Home -l School -l Family`
```

> Each day I log into Todoist and start at the top of my filtered view, which has items identified by context, and I work through each context, starting at highest priority (then by due date).

* Complete tasks by label (context)

Note: The filter (due today | overdue | no due date) filters out any tasks that are due in the future. 

```bash
tod list process -f '(@Work | #Work 💪) & (due today | overdue | no date)'
```

> To optimize this work, I have a CLI [Wrapper App](https://github.com/stacksjb/Shell_Command_Menu) which I have each context loaded into, which then allows me to select each one as a menu option and work through the completed items one by one.


