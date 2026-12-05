---
base: "[[Reading List.base]]"
Category:
  - Agile
Author: David Thomas
Status: Completed
Rating: ⭐️⭐️⭐️
---
En general, es un libro corto 200 paginas. Se siente anticuado, tiene sentido por haber sido escrito en los '90. Creo que no aporta casi nada a cualquier desarrollador con un minimo de experiencia, pero puede ser interesante para alguien que recien inicia en el mundo del agilismo. Conciso, Anticuado, Agilidad. 

- Know what you want to say.
- Know your audience.
- Choose your moment.
- Choose a style.
- Make it look good.
- Involve your audience.
- Be a listener.
- Get back to people.

There are several good books that contain sections on communications within development
teams [Bro95, McC95, DL99]. Make it a point to try to read all three over the next 18
months. In addition, the book Dinosaur Brains [Ber96] discusses the emotional baggage we
all bring to the work environment.

As mentioned in The power of plain Text, we recommend representing configuration
metadata in plain text—it makes life that much easier. But when should a program read this configuration? Many programs will scan such things only at startup, which is unfortunate. If you need to change the configuration, this forces you to restart the application. A more flexible approach is to write programs that can reload their configuration while they're running. This flexibility comes at a cost: it is more complex to implement.

So consider how your application will be used: if it is a long-running server process, you will want to provide some way to reread and apply metadata while the program is running. For a small client GUI application that restarts quickly, you may not need to.

## Documenting Requirements

So you are sitting down with the users and prying genuine requirements from them. You come across a few likely scenarios that describe what the application needs to do. Ever the professional, you want to write these down and publish a document that everyone can use as a basis for discussions—the developers, the end users, and the project sponsors. That's a pretty wide audience.

Ivar Jacobson [Jac94] proposed the concept of use cases to capture requirements. They let you describe a particular use of the system— not in terms of user interface, but in a more abstract fashion. Unfortunately, Jacobson's book was a little vague on details, so there are now many different opinions on what a use case should be. Is it formal or informal, simple prose or a structured document (like a form)? What level of detail is appropriate (remember we have a wide audience)?

One way of looking at use cases is to emphasize their goal-driven nature. Alistair Cockburn has a paper that describes this approach, as well as templates that can be used (strictly or not) as a starting place ([Coc97a], also online at [URL 46]). Figure 7.1 on the following page shows an abbreviated example of his template, while Figure 7.2 shows his sample use case.

Workflow can be captured with UML activity diagrams, and conceptual-level class diagrams can
sometimes be useful for modeling the business at hand. But true use cases are textual descriptions,
with a hierarchy and cross-links. Use cases can contain hyperlinks to other use cases, and they can
be nested within each other. It seems incredible to us that anyone would seriously consider documenting information this dense using only simplistic stick people such as Figure 7.3. Don't be a slave to any notation; use whatever method best communicates the requirements with your audience.

## Feature Creep

Many projects failures are blamed on an increase in scope—also known as feature bloat, creeping featurism, or requirements creep. This is an aspect of the boiled-frog syndrome from Stone Soup
and Boiled Frogs. What can we do to prevent requirements from creeping up on us?

In the literature, you will find descriptions of many metrics, such as bugs reported and fixed, defect density, cohesion, coupling, function points, lines of code, and so on. These metrics may be tracked
by hand or with software. Unfortunately, not many projects seem to track requirements actively. This means that they have no way to report on changes of scope—who requested a feature, who approved it, total number of requests approved, and so on.

The key to managing growth of requirements is to point out each new feature's impact on the schedule to the project sponsors. When the project is a year late from initial estimates and accusations start flying, it can be helpful to have an accurate, complete picture of how, and when, requirements growth occurred. It's easy to get sucked into the "just one more feature" maelstrom, but by tracking requirements you can get a clearer picture that "just one more feature" is really the fifteenth new feature added this month.

## Maintain a Glossary

As soon as you start discussing requirements, users and domain experts will use certain terms that have specific meaning to them. They may differentiate between a "client" and a "customer," for example. It would then be inappropriate to use either word casually in the system. Create and maintain a project glossary—one place that defines all the specific terms and vocabulary used in a project. All participants in the project, from end users to support staff, should use the glossary to ensure consistency. This implies that the glossary needs to be widely accessible—a good argument for Web-based documentation (more on that in a moment).

## There Must Be an Easier Way!
Sometimes you will find yourself working on a problem that seems much harder than you thought it should be. Maybe it feels like you're going down the wrong path—that there must be an easier way than this! Perhaps you are running late on the schedule now, or even despair of ever getting the system to work because this particular problem is "impossible." That's when you step back a pace and ask yourself these questions:
- Is there an easier way?
- Are you trying to solve the right problem, or have you been distracted by a peripheral technicality?
- Why is this thing a problem?
- What is it that's making it so hard to solve?
- Does it have to be done this way?
- Does it have to be done at all?

Many times a surprising revelation will come to you as you try to answer one of these questions. Many times a reinterpretation of the requirements can make a whole set of problems go away just
like the Gordian knot.
All you need are the real constraints, the misleading constraints, and the wisdom to know the difference.

Challenges

- Take a hard look at whatever difficult problem you are embroiled in today. Can you cut the Gordian knot? Ask yourself the key questions we outlined above, especially "Does it have to be done this way?"
- Were you handed a set of constraints when you signed on to your current project? Are they all still applicable, and is the interpretation of them still valid?

## Further Reading

**Books**

Computing books can be expensive, but choose carefully and they're a worthwhile investment. Here are a handful of the many we like.

**Analysis and Design**

- **Object-Oriented Software Construction, 2nd Edition.** Bertrand Meyer's epic book on the fundamentals of object-oriented development, all in about 1,300 pages [Mey97b].
- **Design Patterns.** A design pattern describes a way to solve a particular class of problems at a higher level than a programming language idiom. This now-classic book [GHJV95] by the Gang of Four describes 23 basic design patterns, including Proxy, Visitor, and Singleton.
- **Analysis Patterns.** A treasure trove of high-level, architectural patterns taken from a wide variety of real-world projects and distilled in book form. A relatively quick way to gain the insight of many years of modeling experience [Fow96].

**Teams and Projects**

- **The Mythical Man Month.** Fred Brooks' classic on the perils of organizing project teams, recently updated [Bro95].
- **Dynamics of Software Development.** A series of short essays on building software in large teams, focusing on the dynamics between team members, and between the team and the rest of the world [McC95].
- **Surviving Object-Oriented Projects: A Manager's Guide.** Alistair Cockburn's "reports from the trenches" illustrate many of the perils and pitfalls of managing an OO project, especially your first one. Mr. Cockburn provides tips and techniques to get you through the most common problems [Coc97b].

**Specific Environments**

- **Unix.** W. Richard Stevens has several excellent books, including _Advanced Programming in the Unix Environment_ and the _Unix Network Programming_ books [Ste92, Ste98, Ste99].
- **Windows.** Marshall Brain's _Win32 System Services_ [Bra95] is a concise reference to the low-level APIs. Charles Petzold's _Programming Windows_ [Pet98] is the bible of Windows GUI development.
- **C++.** As soon as you find yourself on a C++ project, run, don't walk, to the bookstore and get Scott Meyers' _Effective C++_, and possibly _More Effective C++_ [Mey97a, Mey96]. For building systems of any appreciable size, you need John Lakos' _Large-Scale C++ Software Design_ [Lak96]. For advanced techniques, turn to Jim Coplien's _Advanced C++ Programming Styles and Idioms_ [Cop92].

In addition, the O'Reilly Nutshell series (www.ora.com) gives quick, comprehensive treatments of miscellaneous topics and languages such as Perl, yacc, sendmail, Windows internals, and regular expressions.
