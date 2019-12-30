**This page is a brief summary of why the calibration process implemented by Avra Labs Eye Control is effective, especially in achieving eye-tracking accuracy improvements of about 3x compared to other animations.**

The creators of the Avra Labs asked a question: When performing the out-of-the-box Tobii eye-tracking calibration, why may re-calibrating improve eye-tracking accuracy? Why does recalibrating improve accuracy in some areas and perhaps remains the same or weakens in other areas of the screen when recalibrating?

Humans respond to the calibration process differently each time; no 2 calibrations are the same. Calibration is intended to compensate for deviations in our eyes relative to a robotic eye, but the calibration is only as accurate as the human eye's ability to follow the animation presented during calibration. How can we minimize the human error in calibrating, or in other words design a user experience so captivating for the human eye that the user has no choice but to follow the software designer's intended gaze path? Hence, the solution for achieving greater eye-tracking accuracy wasn't in getting more costly hardware but rather creating an on-screen animation that retains the user's attention more effectively.

You must have noticed a small insect flying around in a large room. This is proof that optical attention can be captivated by small changes in your field of view and it's very tempting to look where the insect is going and your eyes can't help but notice it. Hence similar to the flying insect, we want to create an animation that concentrates the user's gaze towards our intended calibration point.

The solution begins with a circle large enough that the user can notice, which shrinks towards the center of the calibration stimulus. As the circle shrinks when the user looks at it, a pair of insect-like pixel blocks appear. 1 insect is the current detected gaze location, and the other is a mirror reflection of it and they both get re-centered every 200 ms. From the user's standpoint these insects move at random since eye-gaze paths are relatively random and move fast enough that there's no chance for the eyes to actually "stare" at them forcefully. Hence, the process to the user appears effortless and is creates a mental workload similar to the way you read words in a book and the animation does all the effort of guiding the eyes where they need to gaze.

[[/images/calsupportimg1.png|Animation re-centering]]

Eye gaze path illustration demonstrating how eyes must pass through the center of the calibraiton point leading to symmetry along the center.

[[/images/calsupportimg2.png|Animation gaze path]]

Collected gaze pionts when averaged leads to very accurate calibration.

[[/images/calsupportimg3.png|Accuracy Radius]]

