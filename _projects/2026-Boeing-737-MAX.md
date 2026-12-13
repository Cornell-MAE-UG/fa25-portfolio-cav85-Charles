---
layout: project
title: Boeing 737 Max Analysis
description: Ethics analysis essay for Boeing 737 MAX incidents
technologies: [N/A]
image: /assets/images/united_737_max9_front.jpg
---


## Project Overview

This project examines the engineering decisions,
safety considerations, and ethical implications
associated with the Boeing 737 MAX.

## Full Report

# What Boeing Expected of 737 MAX Pilots

## Background

The day before Lion Air Flight 610 crashed, pilots flying the same Boeing 737 MAX 8 encountered repeated automatic commands that pushed the nose down. The crew stopped the automatic movement of the horizontal stabilizer and completed the flight. On October 29, 2018, Flight 610 crashed into the Java Sea, killing all 189 people aboard. On March 10, 2019, Ethiopian Airlines Flight 302, another Boeing 737 MAX 8, crashed, killing all 157 aboard. [1, 2]

What stood out to me about the first crew’s experience was how easily someone could use it to argue that pilots already knew enough to handle the problem. How much confidence should an engineer place in that argument when hundreds of lives depend on the outcome?

To compete with Airbus’s fuel-efficient A320neo, Boeing chose to update its existing 737. The larger engines sat higher and farther forward on the wing. Under certain conditions, the new engine housings contributed to a tendency for the nose to pitch up at high angles of attack. Angle of attack describes how the wing is inclined relative to the oncoming airflow. Boeing adapted a flight control function previously used on the KC-46 military tanker, the Maneuvering Characteristics Augmentation System (MCAS), to adjust the horizontal stabilizer and counter this tendency. [1, 3]

## Ethical issues and scope

Should Boeing have explained MCAS in the pilot manual? How much influence should the cost of training have had on that decision? Should the Federal Aviation Administration (FAA) have delegated the stabilizer safety assessment to Boeing? I chose these three questions because the answers all affected how much responsibility Boeing could reasonably place on pilots.

The original MAX had two angle-of-attack sensors, yet MCAS relied on one at a time. A faulty reading could trigger repeated nose-down commands. Boeing classified unintended activation during normal flight as a “major” failure, a category that did not require a second sensor input in this case. Its safety assessment relied in part on pilots recognizing and correcting the unexpected movement. In one simulator scenario, Boeing assumed an average response time of four seconds. A delay beyond ten seconds meant the pilot could lose the ability to recover. [1, 2]

Boeing’s contract with Southwest Airlines included financial penalties if pilots could not fly the new and previous 737 models interchangeably. Avoiding additional simulator training made the MAX more attractive to airlines and reduced Boeing’s financial exposure. Meanwhile, Boeing expanded MCAS to operate at lower speeds and increased its maximum stabilizer movement per activation from 0.55 to 2.5 degrees. The FAA representative who agreed to remove MCAS references from the flight crew manual understood the earlier, more limited design. The FAA engineer who recommended delegating the safety assessment also did not know how much that range had increased. [2, 3]

## Assumptions and definitions

I assume competition increased the importance Boeing placed on cost and schedule. The contract alone cannot tell us whether managers knowingly accepted an unsafe design. I also assume information reached different review teams unevenly. By independent oversight, I mean a reviewer has both the information and the authority to challenge a design. By transparency, I mean giving each person the information needed to make a decision while they can still act on it. A regulator needs an updated assessment of what changed. A pilot needs to know what an unexpected activation looks like and how to respond.

## Ethical analysis

There is a reasonable argument for leaving some automation out of a pilot manual. Pilots already had a procedure for unintended stabilizer movement, and recognizing the movement could be faster than identifying which software caused it. The previous Lion Air crew’s experience gives that argument some weight. But could crews reliably diagnose the problem in four seconds?

In simulator tests, Boeing reproduced the stabilizer movement directly. In flight, the same faulty sensor reading that triggered MCAS could also shake the control column and generate conflicting airspeed and altitude indications. The tests left out those additional distractions. Boeing had tested whether pilots could respond to the movement without establishing how reliably they could identify it among several simultaneous warnings. [1]

The American Society of Mechanical Engineers’ Code of Ethics asks engineers to serve their employers faithfully under Canon 4 and gives public safety priority under Canon 1. [4] I would give safety precedence whenever a design depends on people responding correctly to a potentially fatal failure. Boeing should have explained MCAS in the manual and trained pilots to recognize unintended activation. It should have demonstrated that crews could manage the combined warnings before engineers signed off. The FAA should have retained the assessment until its reviewers understood the expanded design. Pilots and passengers bore the consequences of a decision they had little opportunity to challenge.

## Constraints and solutions

In a 2016 survey of 523 Boeing employees performing delegated functions, nearly 40% reported encountering potential undue pressure. [2] Some engineers may have hesitated to raise objections. Others may have seen only one part of the design. Limited information reduces how much blame I would assign an individual, but an engineer who spots a gap can still document it and request an independent review.

Boeing should give an independent safety team authority to pause approval without exposing employees to retaliation. That team should bring pilots and engineers together to test sensor failures with all associated warnings and compare designs that check both sensors. The FAA should require a fresh review whenever a change in flight control authority affects earlier decisions about training or delegation.

## Conclusion

The earlier Lion Air crew showed that recovery was possible. The question Boeing needed to answer was how consistently other crews could do the same under the conditions they would actually face. As an engineer, I would treat every assumption about a pilot’s response as a design requirement that needs to be tested.

## Sources

[1] NTSB. Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance. ASR-19-01, 2019, pp. 2–8.

[2] U.S. DOT Office of Inspector General. Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident. AV2020037, 2020, pp. 20–25, 34.

[3] U.S. House Committee on Transportation and Infrastructure. The Design, Development & Certification of the Boeing 737 MAX. September 2020, pp. 38–40, 109–114, 149–150.

[4] American Society of Mechanical Engineers. Code of Ethics of Engineers. Society Policy P-15.7, Fundamental Canons 1 and 4.





