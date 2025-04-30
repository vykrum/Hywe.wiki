Weave spatial configurations with precisely formatted input ( index / size / label ) conveying design intent in your browser at [HYWE](https://vykrum.github.io/Hywe/) (www.hywe.co.in)

Proper formatting of the index is of utmost importance for successful generation and its structure is explained below with incrementally advanced examples. While the indices need to be unique, the labels can repeat.

|Space Flow Design Intent| Hywe Syntax| Hywe  Space Configuration
|---|---|---|
| ![image8](https://github.com/user-attachments/assets/f61929ef-88cb-412a-af2c-61961d747808) | (1/10/A),<br>(2/15/B)| ![image10](https://github.com/user-attachments/assets/15b6fca9-2687-4d9f-96ff-858769b4d56b) |
| ![image3](https://github.com/user-attachments/assets/e83bee81-4efe-4ffa-8322-4d42b7ef7b22) | (1/10/A),<br>(2/15/B),<br>(3/20/C)| ![image1](https://github.com/user-attachments/assets/80543840-c6fc-4f80-b4f1-3a1ed23f5b03) |
| ![image5](https://github.com/user-attachments/assets/55a3835c-fbd2-46be-8c06-bbef4998a9fc) | (1/10/A),<br>(2/15/B),<br>(3/20/C),<br>(3.1/15/CA),<br>(3.2/10/CB) | ![image4](https://github.com/user-attachments/assets/f3d94683-a555-4cd8-8ffa-d2a7133a966e) |
| ![image9](https://github.com/user-attachments/assets/e2d2e0f2-f1d4-4356-bd86-9be83a9d5e23) | (1/10/A),<br>(2/15/B),<br>(3/20/C),<br>(3.1/15/CA),<br>(3.2/20/CB),<br>(3.1.1/15/CAA),<br>(3.1.1.1/20/CAAA) | ![image6](https://github.com/user-attachments/assets/63b7041b-35fd-4eb6-95af-91e7968f6ef3) |

|Space Flow Design Intent| Hywe Syntax| Hywe  Space Configuration
|---|---|---|
|![image2](https://github.com/user-attachments/assets/1162482a-3bed-4294-96f5-1e7ded4ee461)|(1/17/Foyer),(<br>2/12/Living),<br>(3/22/Dining),<br>(1.1/10/Study), <br>(2.1/10/Staircase),<br>(3.1/12/Kitchen),<br>(3.2/14/Bed-1),<br>(3.3/18/Bed-2),<br>(3.4/18/Bed-3),<br>(3.1.1/6/Utility),<br>(3.2.1/8/Bath-1),<br>(3.3.1/10/Closet-2),<br>(3.4.1/10/Closet-3),<br>(3.4.2/10/Bath-3),<br>(3.3.1.1/10/Bath-2)|![image7](https://github.com/user-attachments/assets/60766923-0a46-4450-9e39-0c76de6df13b)|

 Code| Sequence| Description
---|---|---
1| VRCWEE | Orientation: Vertical Sequence: Clockwise Start: East
2| VRCWSE | Orientation: Vertical Sequence: Clockwise Start: South-East
3| VRCWSW | Orientation: Vertical Sequence: Clockwise Start: South-West
4| VRCWWW | Orientation: Vertical Sequence: Clockwise Start: West
5| VRCWNW | Orientation: Vertical Sequence: Clockwise Start: North-West
6| VRCWNE | Orientation: Vertical Sequence: Clockwise Start: North-East
11 | HRCWNN | Orientation: Horizontal Sequence: Clockwise Start: North
22 | HRCWNE | Orientation: Horizontal Sequence: Clockwise Start: North-East
33 | HRCWSE | Orientation: Horizontal Sequence: Clockwise Start: South-East
44 | HRCWSS | Orientation: Horizontal Sequence: Clockwise Start: South
55 | HRCWSW | Orientation: Horizontal Sequence: Clockwise Start: South-West
66 | HRCWNW | Orientation: Horizontal Sequence: Clockwise Start: North-West
111 | VRCCEE | Orientation: Vertical Sequence: Counter-Clockwise Start: East
222 | VRCCSE | Orientation: Vertical Sequence: Counter-Clockwise Start: South-East
333 | VRCCSW | Orientation: Vertical Sequence: Counter-Clockwise Start: South-West
444 | VRCCWW | Orientation: Vertical Sequence: Counter-Clockwise Start: West
555 | VRCCNW | Orientation: Vertical Sequence: Counter-Clockwise Start: North-West
666 | VRCCNE | Orientation: Vertical Sequence: Counter-Clockwise Start: North-East
1111| HRCCNN | Orientation: Horizontal Sequence: Counter-Clockwise Start: North
2222| HRCCNE | Orientation: Horizontal Sequence: Counter-Clockwise Start: North-East
3333| HRCCSE | Orientation: Horizontal Sequence: Counter-Clockwise Start: South-East
4444 | HRCCSS | Orientation: Horizontal Sequence: Counter-Clockwise Start: South
5555 | HRCCSW | Orientation: Horizontal Sequence: Counter-Clockwise Start: South-West
6666 | HRCCNW | Orientation: Horizontal Sequence: Counter-Clockwise Start: North-West


I| Start Zone | Description
-- | -- | --
0 | NW | Top-Left
1 | NN | Top-Middle
2 | NE | Top-Right
3 | EE | Right-Middle
4 | SE | Bottom-Right
5 | SS | Bottom-Middle
6 | SW | Bottom-Left
7 | WW | Left-Middle













