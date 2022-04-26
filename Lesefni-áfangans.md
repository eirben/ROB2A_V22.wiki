### [Hugbúnaður](https://www.vexrobotics.com/vexcode/pro-v5) 
Nota Text
### [Rafhlöður og hleðsla](https://kb.vex.com/hc/en-us/articles/360035590152-Charging-the-V5-Battery)
### [Uppfærslur](https://kb.vex.com/hc/en-us/articles/360047646811-Get-Started-with-VEXcode-V5-Firmware)
### [Hlaða fjarstýringu og tengja við controler](https://kb.vex.com/hc/en-us/articles/360047646811-Get-Started-with-VEXcode-V5-Firmware)
### [Byggja vélmenni "Clawboat"](https://content.vexrobotics.com/docs/V5-Clawbot-BuildInstructions-0720.pdf)
### [Tækniupplýsingar](https://kb.vex.com/hc/en-us/categories/360002333191-V5)
Hér eru upplýsingar um mótora,skynjara og annan búnað V5
### [Burðarþol og stangarkraftar](https://skyciv.com/docs/tutorials/truss-tutorials/tutorial-for-truss-method-of-joints/)
## Elta lit
``` C++
  const int CENTER_FOV =158;
  const int OFFSET_X = 15;
int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();



  vexcodeInit();
  
  while(true){
    Brain.Screen.clearLine();
    Vision1.takeSnapshot(BLUE_2);
    if(Vision1.largestObject.exists){
      Brain.Screen.print(Vision1.largestObject.width);
      if(Vision1.largestObject.width < 50){
        RightMotor.spin(reverse);
        LeftMotor.spin(reverse);
      }
      else if(Vision1.largestObject.centerX > CENTER_FOV + OFFSET_X){
        RightMotor.spin(reverse);
        LeftMotor.spin(forward);
      }
      else if (Vision1.largestObject.centerX < CENTER_FOV - OFFSET_X) {
        RightMotor.spin(forward);
        LeftMotor.spin(reverse);
      }
      else{
        RightMotor.stop(brakeType::brake);
        LeftMotor.stop(brakeType::brake);
      }
  }
  
  }
}
```