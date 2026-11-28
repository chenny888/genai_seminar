---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
type: landing

sections:
  - block: markdown
    id: about
    content:
      title: AI & Data Science for Operations
      text: |-
        *An online seminar series*

        This seminar series brings together researchers working on the intersection of generative AI, machine learning, and data science in operations research and operations management. Our aim is to share emerging ideas, discuss new methods, and connect them with operations and decision-making.
    design:
      columns: '1'
      # Soft gradient in the theme colours
      background:
        gradient_mesh:
          enable: true
          animation: none
  - block: markdown
    id: logistics
    content:
      title: Time and link
      text: |-
        **When:** Biweekly on average, on Thursdays from 11:00 a.m. to 12:00 p.m. Eastern Time (ET). See the confirmed dates below.

        **Where:** Online on Zoom: [utoronto.zoom.us/j/86789531596](https://utoronto.zoom.us/j/86789531596)

        **Calendar:** [Add the seminar calendar](https://calendar.google.com/calendar/u/0?cid=MmJmY2Q4NWEzMmVjZTYyOTgwZGM0N2M5YWVmZGFmOTE2M2UyMDBhZTE1MTEwMmVmNzhjMjBiMDJmZDgxNjY0MUBncm91cC5jYWxlbmRhci5nb29nbGUuY29t)

        **Mailing list:** [Subscribe on Google Groups](https://groups.google.com/g/ai-data-operations) or email [ai-data-operations+subscribe@googlegroups.com](mailto:ai-data-operations+subscribe@googlegroups.com) to receive talk announcements.
    design:
      columns: '1'
  - block: markdown
    id: upcoming
    content:
      title: Upcoming talks
      # One entry per talk: title, speaker and date, abstract, and an optional paper link.
      # After the talk, move its entry to content/past-talks.md.
      text: |-
        ### AI Across the Operational Decision Pipeline
        **Jackie Baek**, NYU Stern School of Business · December 10, 2026, 11:00 a.m.–12:00 p.m. ET

        **Abstract:** Turning an operational problem into a decision involves several steps: understanding the problem, processing data, formulating a model, developing a solution, and reviewing and deploying the result. AI can potentially contribute throughout this process, but its role and value depend on where and how it is used. I will begin with a perspective on different approaches to incorporating AI into operational decision-making.

        The main focus of the talk is whether LLMs can design effective algorithms for well-specified OR problems. Across inventory control, queueing networks, and assortment optimization, we give an LLM a single untuned prompt describing the mathematical problem and access to a Python sandbox. The strongest model produces algorithms competitive with the best benchmark methods on nearly all evaluated instances. The generated algorithms often take the form of variants of established OR methods and heuristics. I will discuss what these results suggest about the role of LLMs in algorithm design and research.

        **Bio:** Jackie Baek is an assistant professor of operations management at NYU Stern School of Business. Her research focuses on decision-making in human-AI systems, examining how algorithmic decisions affect people and how people and AI can collaborate to make better decisions.

        ---

        ### TBD
        **Ali Aouad**, MIT Sloan School of Management · December 17, 2026, 11:00 a.m.–12:00 p.m. ET

        **Abstract:** TBD

        ---

        ### TBD
        **Stefanus Jasin**, University of Michigan · January 7, 2027, 11:00 a.m.–12:00 p.m. ET

        **Abstract:** TBD

        ---

        We welcome self-nominations: if you think your talk fits the theme of the series, please contact the [organizers](#organizers).

        [See past talks →](past-talks/)
    design:
      columns: '1'
      background:
        color:
          light: '#f6f8fa'
          dark: '#161b22'
  - block: markdown
    id: organizers
    content:
      title: Organizers
      text: |-
        - [J. George Shanthikumar](https://web.ics.purdue.edu/~jshanthi/) — Purdue University
        - [Cong Shi](https://congshi-research.github.io/) — University of Miami
        - [Ningyuan Chen](http://individual.utoronto.ca/ningyuanchen/) — University of Toronto
    design:
      columns: '1'
---
