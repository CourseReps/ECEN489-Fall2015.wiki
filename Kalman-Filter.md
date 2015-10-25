While calibrating the water flow sensor, we observed that the plot between flow rate and pump rate is not linear due to some noise or error in our measurements of flow rate or due to some process noise. The process model and the observation model of the flow rate after considering noise becomes
		

![models](http://i60.tinypic.com/16avfrm.gif)			
	
As there is some noise involved in our system, the flow rate at time t is not deterministic. So, we need a method to estimate the true value of the flow rate at time t given sensor observations (z) and control inputs (pumprate (p)).	
		
### Bayes Filter	

Bayes Filter is one technique to do state estimation. It estimates the probability distribution of the state of the system (i.e., flowrate) given a sequence of sensor observations(z) and sequence of control inputs(p) i.e.,	
	
![](http://i59.tinypic.com/2gv1mqa.gif)		
	
and using bayes rule and other rules from probability theory, we get a recursive equation as follows		
	
![](http://i62.tinypic.com/rs7y3r.gif)

where 		
	
![](http://i57.tinypic.com/t0swo5.gif) is the process model that says how does the system evolve from timestep t-1 to t given a control input P		
	
![](http://i61.tinypic.com/2nhhstd.gif) is the observation model that gives the likelihood of an observation given the system is in a certain state			
	
The Bayes filter can be divided into two steps 	
   1. Prediction Step		
	
![](http://i58.tinypic.com/29mkrbl.jpg)
   	
   2. Correction Step		
	
![](http://i58.tinypic.com/2qa4oed.gif)
	
	
The Bayes filter is just a general framework for recursive state estimation. It doesn't tell how to calculate those integrals and it doesn't tell about the models and the distributions involved. 	
	
one specific implementation of Bayes Filter is the Kalman filter. Kalman filter can be explained from various viewpoints but here it is explained using the Bayesian framework.
		
### Kalman Filter
The kalman filter assumes that the distributions are Gaussian and the process model and the observation model are linear. If models are linear, then the kalman filter is the optimal estimator (i.e., there is no better way of estimating).	
	
It also assumes the following about the process noise and the measurement noise
	
   1. The mean of process noise and the measurement noise is zero		
		![](http://i58.tinypic.com/30c2cue.gif)		
	
   2. They are mutually uncorrelated i.e., the successive samples of the same noise are uncorrelated		
	
	  The covariance (i.e., correlation in this case as the mean is zero)of process noise or measurement noise is given by	
	
	![](http://i60.tinypic.com/ezhbv5.gif)		
	
	  The process noise and measurement noise are also uncorrelated	

	![](http://i61.tinypic.com/15dqio8.gif)		
	
   3. The initial value of the state is also considered to be a random variable with correlation zero			
	
So, Now we can write the process model P(ft|ft-1,pt) under the above gaussian noise as	
	
& the observation model P(Zt|ft) as		
	
 
After performing some calculations, the mean and covariance of the flow rate at time t is given by the following equations and the estimated value of the flow rate at time t is given by mean.	
	
__Prediction Step__ 	
	
![](http://i59.tinypic.com/svqx4m.gif)		
	
__Correction Step__	
	
![](http://i59.tinypic.com/rwovty.gif)	

Where 	
	A = 1,
	B is the slope of the flow rate vs pump rate curve and	
	C = 1 and	
	Q and R are choosen randomly and	
	Initial value of mean is zero and covariance can be choosen random but not zero and 	
	zt is the measurement from flow sensor at time t	
	
i.e.,	
	
![](http://i57.tinypic.com/1zyyp3a.gif)	
	
![](http://i58.tinypic.com/2hqcksw.gif)
	