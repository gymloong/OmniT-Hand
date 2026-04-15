# OmniT-Hand

  A minimalist underactuated architecture with one finger and one motor, achieving deterministic adaptive grasping. The tripartite advantages of single-motor drive + adaptive enveloping + positional determinism – finding the optimal balance between dexterity, cost, and engineering complexity for humanoid robot hands.
  
<span style="font-size:12px;">  ![image.png](https://raw.atomgit.com/user-images/assets/9373465/49d8d837-2486-4a39-8f52-3da708742561/image.png 'image.png')</span><span style="font-size:12px;"></span>
  
  **Features**
  
1. Underactuated minimalist architecture – one servo drives one finger

3. Deterministic underactuation – balancing adaptability and position controllability

5. Lightweight and modular design – suitable for integration into humanoid robot end effectors

7. Flexible contact and transmission redundancy – improving grasping robustness

9. Extreme cost control – BOM-friendly dexterous hand solution

**Specifications**

-  Degrees of Freedom (DoF): Single finger: 2 DoF (proximal phalanx + distal phalanx), underactuated implementation； Whole hand: Right index and middle fingers each 2 DoF, thumb 1 DoF (rotation), total 5 DoF (two-finger opposing configuration)

-  Load capacity: ≥1 kg

-  Weight: Approx. 80–120 g (including housing and silicone pads, excluding servos); whole hand to be measured

-  Dimensions: Approximately 1:1 adult hand scale, designed for humanoid robot end effectors

-  Grasping range: Can grasp cylindrical objects of diameter 20–80 mm and irregular objects via adaptive enveloping

-  Number of actuators: Only 1 servo per finger (index/middle finger each 1, thumb 1), total 3 servos

-  Transmission form: Double four-bar linkage + ball-head link + torsional spring flexible constraint

-  Contact protection: Silicone pads on fingertip/finger pad for anti-slip and cushioning

**Cost**

Total BOM cost for the whole hand (three fingers) is approximately 1230 RMB, mainly including:
|Servo  |  Cost  |
|--|--|
|feetech hl-3915-c001   x2|approx. 240 RMB each  |
| feetech SCS2332-c003|approx. 150 RMB each | 
| Circuit board |approx. 450 RMB |
|3D printing|approx. 150 RMB  | 

**Assembly demonstration**

See project files – demonstration video and assembly video.





