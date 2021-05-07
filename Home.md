# Welcome to the Trentoniana Transcription & Database Implementation wiki!

## By Nina Brossa, Sarah Hoffman, Dean Peppe, and Alyssa Popper

##### Table of Contents  
- [Project Information](#project-information)
- [Project Diagrams](#project-diagrams)
  * [ER Diagram](#er-diagram)
  * [Schema Diagram](#schema-diagram)
- [Projected Statistics](#projected-statistics)
- [Project Documents](#project-documents)

## Project Information

While the existing website for the Trentoniana oral history website isn’t terrible, there are certainly features that could be improved. Specifically, our group thought the user interface (UI) and website navigation could use some work, as well as the addition of transcripts for each entry. For each of these discussions, we were sure to include our stakeholder and took their feedback heavily into consideration

Our approach involved creating a new website for the Trentoniana archives, including a database for the archives created with PostgreSQL and user-friendly web pages written with Flask and HTML. For the database, the first thing we wanted was to make sure it had all the features of the old website. This includes multiple searchable keywords and participants per archive, archive descriptions, interview date, and audio files. We also added a section for places, in case the Trentoniana ever expands their oral histories beyond Trenton, and the transcripts. Additionally, we also wanted to make the database scalable to allow users to add features in the future, so we used good database creation habits and formatting. For our front end work, we had a heavy focus on a good UI and easy website navigation. On our Search page, we didn’t want to overwhelm the user, so we have limited searching features. Like the database features, we wanted to keep some of the UI features in the old website too, such as the ability to play the oral history files from the page.

The benefits to our approach are clear compared to the older website. When searching for archives, the user has many options, but not an overwhelming amount. While our search results might display just the title and interview date, our search function searches deeper into the database behind the scenes. It’s also very easy to include one or multiple keyword filters in a search using the check boxes on the side. On each Show More page, there is now a link to the corresponding transcript, written by our stakeholders. With how our database is constructed, it should also be very easy to create, edit, or delete entries, keywords, participants, etc. from the website itself.

To use our project as a direct replacement to the old website, there would be several costs to consider. The first major cost would be completing our project. In its current state, many of its features are incomplete. The account functions, the table operations, and keyword functions are all incomplete, so there would need to be time, effort, and potentially money spent trying to fix them. The second major cost would be running the project and everything that comes with that. If the website and database would be run on local hardware, you would have to consider having separate hardware for the project and security features to prevent people from accessing it. If you were to have the project hosted from a cloud, then you have to worry about the monthly fee instead of hardware.

## Project Diagrams

### ER Diagram

![erdiagram](https://raw.githubusercontent.com/TCNJ-degoodj/stage-v-group-5/main/docs/ER%20Diagram.png?token=ANAPQFFG72VLTAHOYXZF5TDAT3TZK)

### Schema Diagram

![schema](https://raw.githubusercontent.com/TCNJ-degoodj/stage-v-group-5/main/docs/Schema%20Diagram.png?token=ANAPQFCRXCTC5SHZMMV2WALAT3TZ6)

## Projected Statistics

**Final Database Size:** Originally 74 audio files, but only about 16 entries now

**Estimated Average number of searches:** 2,218 total views of all files/74= 30

**Estimated Types of searches:** By keywords, participants, and date

## Project Documents

[Presentation Slides](https://github.com/pepped1/database-trentoniana-project/blob/main/docs/Final%20Presentation%20Slides.pdf)

[Final Report](https://github.com/pepped1/database-trentoniana-project/blob/main/docs/Final%20Project%20Report.pdf)
