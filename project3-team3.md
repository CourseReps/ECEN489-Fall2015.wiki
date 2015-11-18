#Project 3- Team 4
##Members:
* Kaimen Walters
* Steven Jinpeng You
* Hai Li
* Pranay Eedara

##Responsibilities:
## 1.PCB Design


![schematic](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/kaimen.walters/projects/3project/team3pcb1.png)

![schematic](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/kaimen.walters/projects/3project/team3pcb2.png)

##2.Mathematical Model   
      

### Measuring Volume of Object:     
       
![](http://i64.tinypic.com/ta4hmc.png)       
    
     
##### FlowChart:     
     
![](http://i66.tinypic.com/10fs1ut.png)       
   
##### Pseudo Code:    
   
![](http://i68.tinypic.com/j08bk7.png)

###Case 2:     
     
![](http://i68.tinypic.com/35c0ww4.png)
####Method 1

#####Basic formula:
![](http://s18.postimg.org/bunrgr0yh/Screenshot_from_2015_11_17_21_42_48.png)

![](http://s18.postimg.org/ucs40ziqh/Screenshot_from_2015_11_17_21_43_49.png)

![](http://s18.postimg.org/a6om23n2x/Screenshot_from_2015_11_17_21_49_43.png)

K is a constant. V1 is the voltage of the pump1. C1, C2 are constants. A1 and A2 are areas of the

leaky hole1 and leaky hole2 respectively. H1, H2 are heights of the reservoirs.

#####Flowchart:

![](http://s18.postimg.org/snj0sx315/Screenshot_from_2015_11_17_22_24_46.png)

#####Pseudo code:

cur_h1=5

cur_h2=6

setpoint1=9

setpoint2=10

While (cur_h1!=setpoint1 or cur_h2!=setpoint2)

{

V1=PID(cur_h1, setpoint1)

V2=PID(cur_h2, setpoint2)

dh1, dh2= coupled_tank(V1, V2, cur_h1, cur_h2)

cur_h1+=dh1

cur_h2+=dh2

}

####Method 2

#####Basic assumption:

The relation between the flow rate and water level height is linear.

#####Flowchart:

![](http://s18.postimg.org/ykmw9qk61/Screenshot_from_2015_11_17_22_47_05.png)

#####Pseudo code:

cur_h1=5

cur_h2=6

setpoint1=9

setpoint2=10

While (cur_h1!=setpoint1 or cur_h2!=setpoint2)

{

V1=PID(cur_h1, setpoint1)

f1_pred=f(V1)

f1_ob=g(flowsensor1_value)

cur_f1=Kalman(f1_pred, f1_ob)

V2=PID(cur_h2, setpoint2)

f2_pred=f(V2)

f2_ob=g(flowsensor2_value)

cur_f2=Kalman(f2_pred, f2_ob)

h1_pred=g(cur_f1)

h2_pred=g(cur_f2)

h1_ob=IRsensor1_value

h2_ob=IRsensor2_value

cur_h1=Kalman(h1_pred, h1_ob)

cur_h2=Kalman(h2_pred, h2_ob)

}
