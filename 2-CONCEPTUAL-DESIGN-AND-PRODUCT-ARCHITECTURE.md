**2.1 Establishing Function**

Table 1: List of all identified functions 

|SlNo|Functions|
|----|---------|
|1|Storage of milk|
|2|Asking for type of milk|
|3|Asking for quality of milk|
|4|Mode of payment| 
|5|Pick the milk|
|6|Place the milk|
|7|Comfirmation of packaging|
|8|Indications of milk dispension|
|9|Provide bill|
|10|Indications regarding wrong cion insertion|

**2.2 Function tree**

<img src="https://github.com/E-Div-Evensem2023/e13repo/blob/main/function%20tree%20pic.jpg" width=800 height=700>

**2.3 Function Clustering**



**2.4 Sub System Identification**

Dispensing Unit<br>
Interface Unit<br>
Payment Unit<br>
Casing<br>


**2.5 Interaction Details**

|Dispensing Unit|Interface Unit |Payment Unit   |
|------------|-------------- |------------   |
|Spatial     |     --        |     --        | 
|Data        |    yes        |     --        |
|Material    |    yes        |    yes        |

|Interface Unit |Dispensing Unit|Payment Unit   |
|------------|-------------- |---------------|
|Spatial|    |     --        |    --         |
|Data|       |     yes       |    yes        |
|Material    |     yes       |    yes        |

|Payment Unit   |Interface Unit |Dispensing Unit|
|------------|-------------- |------------   |
|Spatial     |     --        |    --         |
|Data        |     yes       |    --         |
|Material    |     yes       |    yes        |

**2.6 Establishing Mean-Morphological chart**


**2.7 Concept Generation**
| Serial No. | Subfunctions             | Means 1     | Means 2      | Means 3          | Means 4            |
|------------|--------------------------|-------------|--------------|------------------|--------------------|
| 1          | Input from user          | keypad  ![image](https://github.com/E-Div-Evensem2023/e13repo/assets/131452081/6feddf4e-9113-4b7f-bd77-b66ff1a21476)| lcd screen ![image](https://github.com/E-Div-Evensem2023/e13repo/assets/131452081/dd974585-da3d-4b9d-b5f9-d5af7c5acd93)
  | mode of payment  | card               |
| 2          | Dispensing mechanism     | motor driven| push button  | gripper drop through | auger           |
| 3          | Store packets            | hopper      | magazine style | rack and style | rotary drum        |
| 4          | Transport packets        | conveyor belt | spring loaded | pneumatic tube | vibrating system   |
| 5          | Measuring milk quantity  | flow meter  | load cells   | capacity sensor  |                    |
| 6          |                        |             |              |                  |                    |

2.7.1 Concept-1
2.7.2 Concept-2
2.7.3 Concept-3