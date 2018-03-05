## Paper
I am planning my paper here: https://gingkoapp.com/ospri-chentian-jiang

* Currently, this is mostly a template with my working annotated bibliography.
* Use arrow keys for convenient navigation.
* Try using "view as --> formatted text (html)" to view my writing in a linear form.

## Activity Log
TODO: https://aaalab.stanford.edu/research/social-foundations-of-learning/teachable-agents/  
TODO: explore the references in wikipedia articles that are related to AI and education

* https://en.wikipedia.org/wiki/Adaptive_learning

(TODO: explore deep learning or neural network applications to education)  
(TODO: explore the IEEE database further)

### Week 8-10, 2018
TODO: look into why people play games (video games, board games, icebreakers, etc.)

* implemented the Task and User models from Bellotti et al.'s paper (with the exception of the "difficulty adaptation range" parameter) in this [notebook][model playground] (Jupyter)


### Second Iteration of Research Problem
While writing my annotated bibliography, I became very interested in Bellotti et al.'s paper about "Adaptive Experience Engine for Serious Games". Consequently, I used one of my courses (Design and Analysis of Algorithms) as a real-life example for applying Bellotti et al.'s tree model of serious sandbox games. 

Bellotti et al. proposed a tree representation of a game that includes the "game", "objectives", "missions" and "tasks". By referring to how our [course website/syllabus](https://www2.cs.duke.edu/courses/spring18/compsci330/) breaks down the course into topics, subtopics, examples, etc., I constructed a tree representation of this course. While making this tree, my research problem evolved like so:

1. How can we modify this tree to become more focused on how we learn as individuals?
2. Compared to the course syllabus's topic-by-topic ordering, is there a better ordering of topics that takes into account our learning needs?
3. **How can reinforcement learning sequence topics such that the sequence takes into account our learning needs?**
   * Possible product: a program that uses an adaptation of Bellotti et al.'s experience engine (built on a reinforcement learning algorithm) to sequence topics in a way that "takes into account our learning needs".

### Week 6-7, 2018
TODO: first draft of literature review

* created a "[tree][tree]" in ginkoapp, where I will be planning my paper
* revised annotated bibliography (scroll right to see it in my [tree][tree]) to include:

    J. Beck, M. Stern, and E. Haugsjaa, “Applications of AI in Education,” Crossroads, vol. 3, no. 1, pp. 11–15, Sep. 1996.

    J. Kay, “AI and Education: Grand Challenges,” IEEE Intelligent Systems, vol. 27, no. 5, pp. 66–69, Sep. 2012.

    F. Tanaka and S. Matsuzoe, “Learning Verbs by Teaching a Care-receiving Robot by Children: An Experimental Report,” in Proceedings of the Seventh Annual ACM/IEEE International Conference on Human-Robot Interaction, New York, NY, USA, 2012, pp. 253–254.

    F. Bellotti, R. Berta, A. D. Gloria, and L. Primavera, “Adaptive Experience Engine for Serious Games,” IEEE Transactions on Computational Intelligence and AI in Games, vol. 1, no. 4, pp. 264–280, Dec. 2009.

    K. E. Merrick and M. L. Maher, “Motivated Reinforcement Learning for Adaptive Characters in Open-ended Simulation Games,” in Proceedings of the International Conference on Advances in Computer Entertainment Technology, New York, NY, USA, 2007, pp. 127–134.

* Added links for "Platforms for AI Algorithm Experimentation" in [Resources](Resources.md)
* went to Open Source 101 conference
* watched and took notes on [Games and Education Scholar James Paul Gee on Video Games, Learning, and Literacy](https://www.youtube.com/watch?v=LNfPdaKYOPI) (YouTube)
* completed the second iteration of my research question and brainstormed a product that can be derived from this research question

### Week 5-6, 2018
* made this repo
* added wiki: home, resources
* specific exploration of reinforcement learning and education - saved relevant articles from the following database queries:
  * arXiv: "reinforcement AND learning AND education" in the abstract field
  * ACM: "reinforcement AND learning" in the keywords field and "education" in the abstract field
  * IEEE:  "reinforcement AND learning" in the keywords field and "education" in the abstract field
* general exploration of education tech and AI - saved relevant articles from the following database queries:
  * arXiv: "education" in the subject field 
  * arXiv: "education technology review" in the abstract field
  * arXiv: "education AND AI" in the abstract field
  * ERIC: "artificial intelligence or ai or a.i." in the abstract field
  * ERIC: "education AND technology AND review" in the abstract field
  * ACM: "education technology review" in the abstract field
  * ACM: "AI AND education" in the abstract field

### First Iteration of Research Problem
* How can reinforcement learning (RL) be applied to education? Can we create useful models of students using RL?
* Can RL be applied to learning-by-teaching?

[tree]: https://gingkoapp.com/ospri-chentian-jiang
[model playground]: https://github.com/chen10an/ospri-ai/blob/master/Model%20Playground.ipynb
