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

        **Mailing list:** [Subscribe on Google Groups](https://groups.google.com/g/ai-data-operations) to receive talk announcements.
    design:
      columns: '1'
  - block: markdown
    id: upcoming
    content:
      title: Upcoming talks
      # One entry per talk: title, speaker and date, abstract, and an optional paper link.
      # After the talk, move its entry to content/past-talks.md.
      text: |-
        ### The Sign Estimator: Preference Modeling for AI Alignment under Heterogeneity
        **Ali Aouad**, MIT Sloan School of Management · December 17, 2026, 11:00 a.m.–12:00 p.m. ET

        **Abstract:** Traditional LLM alignment methods are vulnerable to heterogeneity in human preferences. Fitting a naïve probabilistic model to pairwise comparison data (say over prompt-completion pairs) yields an inconsistent estimate of the population-average utility—a canonical measure of social welfare.

        We propose a new method, dubbed the sign estimator, that provides a simple, provably consistent, and efficient estimator by replacing cross-entropy with binary classification loss in the aggregation step. This simple modification recovers consistent ordinal alignment under mild assumptions and achieves the first polynomial finite-sample error bounds in this setting.

        In realistic simulations of LLM alignment using digital twins, the sign estimator substantially reduces preference distortion over a panel of simulated personas, cutting (angular) estimation error by nearly 35% and decreasing disagreement with true population preferences from 12% to 8% compared to standard RLHF. Our method also compares favorably to panel data heuristics that explicitly model user heterogeneity and require tracking individual-level preference data—all while maintaining the implementation simplicity of existing LLM alignment pipelines.

        Time permitting, I will also present our results on a scaling law for post-training from preference data.

        Joint work with Aymane El Gadarri (MIT ORC) and Vivek Farias (MIT Sloan).

        **Papers:** [The Sign Estimator: LLM Alignment in the Face of Choice Heterogeneity](https://arxiv.org/abs/2510.23965) · [Revisiting Scaling Laws for Reward Optimization](https://arxiv.org/abs/2609.38526)

        **Bio:** Ali Aouad is the Gordon Y Billard Associate Professor in Management at the MIT Sloan School of Management and an Associate Professor of Operations Management. His research broadly studies algorithms and decision processes under uncertainty. It covers areas such as the operations and economics of supply chains and marketplaces, the management of food security and agricultural operations, and the alignment of AI systems. His work earned awards that include the 2024 POMS Analytics Research Challenge Prize, the 2022 INFORMS Second Prize of the Junior Faculty Interest Group, and a selection for funding in the European Research Council’s 2022 HORIZON Starting Grant. Before MIT, he was an Associate Professor at London Business School (UK) and held visiting positions at Stanford GSB and UC Berkeley’s Simon Institute for the Theory of Computing. Between 2017 and 2019, he was an applied scientist at Uber Technologies, where he contributed to new matching and pricing technology and product innovations. Ali earned his PhD in Operations Research from MIT ORC in 2017.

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
