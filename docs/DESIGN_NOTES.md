# Design Notes — Student Mental Health and Wellness Hub

**Mark Jazper R. Edades · BSIT IDA2**

## 1. Target Audience

I designed this site for students who are balancing assignments, exams, and time for themselves. Someone visiting between classes might have only a few minutes. From the homepage, they can go straight to a breathing exercise, plan a study session, or find the University of Baguio’s counseling contact information.

## 2. Persuasive Goal and Elements

I want visitors to take one small step they can manage today. On Stress Tips, a student can open “Gentle breathing” and try one activity. On Study Time Breakdown, the starting values are 25 minutes of study, a 5-minute break, and four sessions. Seeing that this adds up to two hours helps students decide whether the plan fits their day. They can change the numbers to fit the time they actually have.

## 3. Four POUR Accessibility Findings

These findings come from reviewing the published HTML and CSS.

| Principle | Finding |
|---|---|
| Perceivable | The study calculator displays its results in text as well as a colored bar. The default result gives 100 minutes of study and 20 minutes of breaks, so color is optional for understanding the split. |
| Operable | Help & FAQ uses native HTML disclosure controls. A keyboard user can reach a question with Tab and expand or collapse the answer with Enter or Space. |
| Understandable | The feedback form labels Name, Age, and Email as optional and Message as required. Students can tell which details they need to provide before submitting. |
| Robust | The study calculator connects each label to its number field through matching HTML identifiers. It also marks the results as a polite live region so assistive technology can announce a recalculation. |

## 4. Two Design Trade-offs

1. **Stacking cards on phones.** A single column gives each homepage card more room for its title and link. The trade-off is that students scroll farther to reach the last card.
2. **Collapsing FAQ answers.** Showing the questions first makes it easier to scan for a topic like contacting a counselor. Reading an answer takes one extra action.

## 5. Ethical Consideration

A student looking for help might mistake the feedback box for a private counseling service. The About page identifies the hub as a student project and makes personal details optional. The form uses email, so even a visitor who skips the Email field may reveal their address when sending. For personal concerns, the Counseling page directs students to the appropriate service.

## 6. Credits

- **Wellness information and campus contacts.** [World Health Organization’s stress Q&A](https://www.who.int/news-room/questions-and-answers/item/stress) and [University of Baguio counseling services](https://ubaguio.edu/support/ccsd/).
- **Educational videos.** [Kids Love Yoga breathing activity](https://www.kidsloveyoga.org.uk/post/breathing-activity-video-world-mental-health-day), [The Open University’s OpenLearn study material](https://www.open.edu/openlearn/mod/oucontent/view.php?id=105653&section=_unit3.2.2), and [American Foundation for Suicide Prevention’s *It’s Real*](https://afsp.org/itsreal/).
- **Photo sources.** [Psycix](https://www.psycix.com/pictures/blog/large/the-benefits-of-mindfulness-for-students-and-academic-success_4.webp), [Residency Advisor](https://cdn.residencyadvisor.com/images/articles_v1_rewrite/v1_MEDICAL_SCHOOL_LIFE_AND_EXAMS_TEST_ANXIETY_MANAGEMENT_ultimate_guide_breathing_exercises-step3-medical-student-practicing-mindful-breat-1008.png), [Learning with Angie](https://learningwithangie.com/wp-content/uploads/2025/10/image_1759978127969.jpg), [Sparkl](https://asset.sparkl.me/pb/blogs-image/img/beafdbb4ae214f7baf59d34d06c427af.jpg), [Notre Dame de Namur University](https://www.ndnu.edu/articles/images/soe/A%20school%20counselor%20smiles%20as%20he%20listens%20to%20a%20young%20male%20student%20speaking.jpg), [ePedagogika](https://epedagogika.pl/appFiles/site_141/images/doc/nqTVCgAeXRZOQNu.png).
