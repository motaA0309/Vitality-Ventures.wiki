# Design Progress Overview
## Conference poster & Promotional Material
> <img width="700px" alt="Conference poster-Team28 DECO3500" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/DECO3500%20A2%20Poster%20(1).png">
**_Conference poster_**

| **brochure page1** | **brochure page2**| **brochure page3** | **brochure page4**
| --------------- | --------------- | --------------- | --------------- |
|<img width="300px" alt="brochure page1" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/Promotional%20Material-brochure1.png"> | <img width="300px" alt="brochure page2" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/Promotional%20Material-brochure2.png">  | <img width="300px" alt="brochure page3" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/Promotional%20Material-brochure3.png">  | <img width="300px" alt="brochure page4" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/Promotional%20Material-brochure4.png">  |

**_Brochure as promotional material on the tradeshow session_**

> <img width="800px" alt="kickstart video-Team28 DECO3500" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/kickstart%20video%20clip.png">
_**Kickstart videp Youtube Link:**_ https://www.youtube.com/watch?v=32Fq1ZC1RHk <br>
_**This Youtube link is for our kickstart video as one format of promotional Materials**_

> <img width="600px" alt="kickstart video-Team28 DECO3500" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/promotional%20website.jpg">
_**Promotional Website Link:**_ https://kitchenconnect3.godaddysites.com/ <br>


> <img width="800px" alt="kickstart video-Team28 DECO3500" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/IG%20account.png">
_**Promotional Instagram Profile:**_ https://www.instagram.com/kitchenconnect2024/?igsh=OWQ3NWI1OWE2MHB0&utm_source=qr <br>

## Prototype
AR Prototype Features
| **Checkable Recipe Steps** | **Ingredients List**| **Cooking Timer** |
| --------------- | --------------- | --------------- |
|<img width="300px" alt="Checkable Recipe Steps" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/steps.png"> | <img width="300px" alt="Ingredients List" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/ingredients%20list.png">  | <img width="300px" alt="Cooking Timer" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/timer.png">  |
| Animated Ingredients Avatars | Highlight Finger | Take Photos and videos to Share |
|<img width="300px" alt="Animated Ingredients Avatars" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/Avatar.png"> | <img width="300px" alt="Highlight Finger" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/highlight%20finger.png">  | <img width="300px" alt="Take Photos and videos to Share" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/photo%20share.png">  |

WebApp Prototype Features
| **Live Streaming** | **Shared Album**| **Customized Recipe book** |
| --------------- | --------------- | --------------- |
|<img width="300px" alt="Live Streaming Webpage" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/live%20streaming.png"> | <img width="300px" alt="shared album webpage" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/shared%20album.png">  | <img width="300px" alt="editable recipe book" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/recipe%20book.png">  |

### Instructions for how to deploy and use this prototype
_**Instruction for KitchenConnect AR Features:**_
* Open the application 3500_2 (Tomato Egg Salad) or 3500_3 (Tomato Mushroom Pasta) in Hololens.
* Follow the steps in the recipe on the right. Tick the checkbox of each step when it is done.
* The ingredients are listed on the left. Users can put the ingredients prepared beneath it.
* The highlighting finger is controlled by the web application users to point out where they want the AR application user to look at (Simulation only).
* Use the clock button to start the timer when needed.
* Characters of ingredients (such as egg and tomato) will provide some hints and encouragment during the cooking process.
* A congratulation message will pop up when all the steps are done.

<br>

_**Instruction for KitchenConnect WebApp**_
<br>
* Open Microsoft hololens application and choose to the live stream option
* Leave this open on the screen
* Open OBS or an equivalent streaming device, and choose to stream to Youtube
* On a diffrent computer -
> Once the stream is active copy this part of the youtube URL following the part "v="
> For this link https://www.youtube.com/watch?v=9P_xmUdbeus the ID would be "9P_xmUdbeus"
> --- Find this part of the code in index HTML and replace the ID after "embed/" and before "?" with the ID attained in the previous step --- <br>
> <iframe src="[https://www.youtube.com/embed/[INSERT](https://www.youtube.com/embed/%5bINSERT) ID HERE]?autoplay=1&controls=0&modestbranding=1&showinfo=0" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe> <br>
> Now when you open this webpage it will receive the stream feed from youtube of the hololens app.

## Summary
### What is the problem/opportunity space
The close connection between food culture and family or friendship bonds has long been regarded as a key link in maintaining family harmony and fostering social interaction. Through cooking and eating together, family members pass down traditions, strengthen relationships, and deepen mutual understanding (Huang et al., 2024). Similarly, friends often cook for each other or share meals together. However, with globalization and urbanization, many young people no longer remain in their hometowns but start new lives elsewhere, distancing themselves from familiar cooking practices and environments. Research (Morshed et al., 2022) shows that 62.39% of international students often eat alone, which is linked to anxiety and depression, highlighting the need to improve social cooking and healthy eating habits to support mental well-being. Given the importance of food as a social connector and basic daily necessity, it is essential to provide opportunities for personalized cooking guidance that also reinforces family and friendship bonds. 

### How to address it?
The Design Solution enables a primary user (a young individual living in a new location) to learn new recipes while wearing an AR device, with remote observation, communication, and guidance provided by another user (typically the primary user's family or friends). After selecting a recipe, the AR device user will see a floating checklist in the Hololens interface, guiding them step-by-step through the cooking process. This enhances the instructional experience, as frequently checking a phone for video or text instructions can be inconvenient for certain recipes. The floating recipe instructions cover ingredient preparation and kitchen tool usage. Additionally, a list of ingredients appears on one side of the Hololens display, helping users easily confirm and prepare the necessary items. Users can also start a countdown timer by simply tapping an icon on the screen, eliminating the need to set a timer separately on their phone. To make the cooking experience more engaging, animated ingredient avatars appear near the workspace, offering encouraging messages. After completing each step, users receive a celebratory pop-up to boost satisfaction. Remote users, such as friends or family, can observe via the WebApp's live streaming feature and use the "highlight finger" tool to pinpoint areas in the Hololens field of view, providing real-time guidance and communication. This AR-enabled collaboration creates an immersive cooking experience. Both users can take photos or record videos during the process, and they will be prompted to share their experiences in a shared album on the WebApp. The primary user can also invite others to customize and annotate the recipe, creating a personalized version.

## Process

Initially, our team explored various domains through discussions based on personal life experiences, design implications, and academic resources, identifying health and diet as key focus areas. We agreed that common challenges in this space presented potential for design solutions, leading us to select Health & Diet as our problem domain.
We delved deeper into existing design solutions and, through brainstorming and mind mapping, refined several concepts:
1. An application with animated ingredients that offers step-by-step, interactive recipes with social features like photo sharing.
2. A social cooking app that groups users to cook together by assigning ingredients and promoting interaction.
3. A gamified cooking app where users complete tasks, earn points, and collaborate or compete with friends.
4. A recipe recommendation app tailored to social interactions, preferences, and local ingredients, supporting collaborative meal prep.<br>
<br>
After merging and restructuring these ideas, we formed our initial design concept in Stage 1: an app that provides an interactive cooking experience, allowing users to follow custom or preset recipes while cooking together through live video feeds. Features include role-playing as ingredients, peer teaching, celebratory animations, and photo sharing post-recipe. The app aims to foster social connections by matching users with similar cooking interests and creating engaging, humorous cooking session recaps.
We created low-fidelity prototypes, storyboards, and user persona, conducting user tests and interviews with five users to gather feedback. <br>
> <img width="800px" alt="storyboard-stage1" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/stage1_storybard.jpg">

_**Storyboard-stage1**_ <br>

> <img width="800px" alt="storyboard-stage1" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/stage1_storybard.jpg">
_**User Persona**_ <br>

> <img width="800px" alt="low-fidelity prototype-stage1" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/Low-fidelity_prototype_1.jpg">

_**Low-fidelity Prototype in Stage1**_

During week 8’s stand-up session, we received feedback suggesting we narrow the focus, either on a socially-driven or instructional experience, while enhancing interactions beyond audio-visual communication. Besides, we also conducted user testing with the low-fidelity paper prototype in stage1 to get the corresponding improvement direction.
<br>
To refine the concept, we proposed ideas like AR glasses for real-time cooking instructions, multi-camera setups for immersive views, and physical sensors to monitor cooking metrics, offering real-time feedback. <br>
After further academic research and background investigation, we have gained an understanding of the advantages of AR technology and its range of applications and fields. Learning is inherently driven by curiosity, and AR holds great potential to enhance cooking tutorial. As people are increasingly familiar with AR, they are open to adopting it for learning purposes (Xu et al., 2023). AR addresses common challenges in remote cooking, such as multitasking with occupied hands, through voice or gaze interactions and real-time information projection (Huang et al., 2024). It also fosters immersive communication by enabling natural interactions during cooking sessions (Lee et al., 2023). <br>
Ultimately, we selected the use of AR technology to sync the primary user’s view with a secondary user for better communication without needing to hold a phone. User feedback indicated time zone differences made simultaneous cooking difficult, so we adapted the design: one user wears AR glasses to cook, while the secondary user interacts and guides them through a mobile app.
Based on this Stage 2 concept, we created a new storyboard with an AR-featured prototype combined with a mobile app and simulated the cooking process with four rounds of user testing. 

> <img width="800px" alt="storyboard-stage1" src="https://github.com/user-attachments/assets/66da988c-4fb4-4a7e-bd95-d6388bfd2147">

_**Storyboard-stage2**_ <br>

> <img width="800px" alt="Low-fidelity AR prototype-stage2" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/Low-fidelity_AR_prototype.jpg">

_**Low-fidelity AR Prototype in Stage2**_

The feedback gathered from the user testing with low-fidelity AR Prototype led us to add features like ingredient lists and cooking timers, beyond just step-by-step instructions and animated avatars.
Before the final trade show, we conducted further testing using the prototype to cook tomato mushroom pasta, gathering additional insights for future design improvements.


## Work Distribution Chart
> <img width="800px" alt="Low-fidelity AR prototype-stage2" src="https://github.com/motaA0309/Vitality-Ventures/blob/main/assets/pictures/work%20distribution%20final.png">

## Reference List
* Chen, Jiefei. “Design and Application of AR-Based 3D Courseware for Elderly Education.” In Proceedings of the 15th International Conference on Education Technology and Computers, 127–34. ICETC ’23. New York, NY, USA: Association for Computing Machinery, 2024. https://doi.org/10.1145/3629296.3629316.
* Huang, Yuru, Liyi Xu, You Zhou, Qiongyan Chen, Zhiqing Wu, Li Feng, and Mingming Fan. “Toward Leveraging Augmented Reality (AR) for Enhancing Remote Intergenerational Communication in Cooking Scenarios.” In Proceedings of the Eleventh International Symposium of Chinese CHI, 491–96. CHCHI ’23. New York, NY, USA: Association for Computing Machinery, 2024. https://doi.org/10.1145/3629606.3629658.
* Lee, Kyungjun, Hong Li, Muhammad Rizky Wellyanto, Yu Jiang Tham, Andrés Monroy-Hernández, Fannie Liu, Brian A. Smith, and Rajan Vaish. “Exploring Immersive Interpersonal Communication via AR.” Proc. ACM Hum.-Comput. Interact. 7, no. CSCW1 (2023): 50:1-50:25. https://doi.org/10.1145/3579483.
* Morshed, M. B., Kulkarni, S. S., Saha, K., Li, R., Roper, L. G., Nachman, L., Lu, H., Mirabella, L., Srivastava, S., de Barbaro, K., de Choudhury, M., Plötz, T., & Abowd, G. (2022). Food, Mood, Context: Examining College Students’ Eating Context and Mental Well-being. ACM Transactions on Computing for Healthcare, 3(4), 1–26. https://doi.org/10.1145/3533390
* Xu, Ningning, Jiachen Liang, Kexiang Shuai, Yuwen Li, and Jiaqi Yan. “HeritageSite AR: An Exploration Game for Quality Education and Sustainable Cultural Heritage✱.” In Extended Abstracts of the 2023 CHI Conference on Human Factors in Computing Systems, 1–8. CHI EA ’23. New York, NY, USA: Association for Computing Machinery, 2023. https://doi.org/10.1145/3544549.3583837.





