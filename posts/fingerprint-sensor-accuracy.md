---
title: "Fingerprint Sensor Accuracy"
tags: [fingerprint recognition, biometric authentication, sensor accuracy, security, fingerprint sensors]
---

## Introduction
For my tech blog project, I chose to research how accurate fingerprint sensors are under different everyday conditions. Most people, including myself, use fingerprint recognition on their phones, laptops, and other devices without really thinking about how it works unless it doesn't recognize their finger. I want to learn more about how fingerprint sensors work and why they sometimes have trouble recognizing a fingerprint. For my project, I am going to focus on whether having wet or dirty fingers or placing my finger at a different angle affects how well the sensor works. I also want to understand why certain conditions might cause the sensor to reject a fingerprint even when it belongs to the correct person.


I think this topic is important because so many people rely on fingerprint recognition to keep their personal information safe. People use it to unlock their devices, access apps, and sometimes even approve payments. If a fingerprint sensor does not work correctly, it can become frustrating, especially when someone needs to access their device quickly. I also think it is important to understand how dependable this technology actually is when it comes to security. Even though fingerprint recognition is supposed to make accessing devices easier and safer, there are still situations where it might not work as expected. I want to see how much everyday conditions affect its accuracy and whether some conditions cause more problems than others.


The main question I want to answer in this blog is how accurate fingerprint sensors really are when they are used under different conditions. To test this, I plan to use my laptop's fingerprint sensor and try unlocking it 20 different times. I will test it with my finger clean and dry, wet, dirty, and placed at different angles. I will record which attempts work and which ones don't so I can compare the results. I also want to look into how fingerprint recognition compares to other security methods, such as Face ID. By the end of this project, I hope to have a better understanding of how reliable fingerprint sensors are and whether certain everyday conditions make them less accurate.

# Research Method: Testing Fingerprint Sensor Accuracy
For my experiment I wanted to see how well fingerprint sensors work under different conditions. I chose my Mac books built in fingerprint sensor because Mac books are a widespread regularly used device. This is a good example of how people use finger print recognition in their everyday lives 

# **Experimental Setup:**

Device: Mac book air 

Operating system: MacOS Ventura, Version 13.3

Tool: Built-in fingerprint sensor

Number of attempts: 20 per condition

Total attempts: 80

**Testing conditions:** Clean and dry finger, wet finger, dirty finger, and finger placed at a different angle.

I will lock my laptop and attempt to unlock it using the same registered fingerprint. I will record whether the sensor recognizes my finger or rejects it. I will use the same laptop sensor and my same finger for each attempt.

A rejection occurs when a fingerprint sensor cannot recognize the fingerprint of the person trying to unlock it (me). I will calculate the rejection rate for each condition by dividing the number of unsuccessful attempts by the total number of attempts and multiplying it by 100.

# **Experimental results**
### Fingerprint Sensor Accuracy Results

| Fingerprint Condition | Total Attempts | Successful Attempts | Failed Attempts | Success Rate | False Rejection Rate |
|---|---|---|---|---|---|
| Clean and dry | 20 | 20 | 0 | 100% | 0% |
| Wet | 10 | 0 | 10 | 0% | 100% |
| Dirty | 20 | 0 | 20 | 0% | 100% |
| Different angle | 20 | 14 | 6 | 70% | 30% |
| **Total** | **70** | **34** | **36** | **48.6%** | **51.4%** |
### Chart: Fingerprint Recognition Success and Failure Rates

| Finger Condition | Recognition Results | Success Rate | False Rejection Rate |
|---|---|---|---|
| Clean and dry | 🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩 | 100% | 0% |
| Wet | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 | 0% | 100% |
| Dirty | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 | 0% | 100% |
| Different angle | 🟩🟩🟩🟩🟩🟩🟩🟥🟥🟥 | 70% | 30% |

**Chart Key:**

- 🟩 Successful fingerprint recognition
- 🟥 Failed fingerprint recognition
- Each square represents 10%.

**Source:** My fingerprint sensor experiment, consisting of 70 total attempts.

Analysis: What patterns did I find?
Some of the key questions that I had about this project were why would a fingerprint sensor reject a fingerprint belonging to the right person? It is because fingerprint sensors depend on the detection of ridges and valleys that exist on fingerprints of an individual. If there is any kind of interference with the working of the sensor then it will find it hard to detect the fingerprint of the individual.

Interference from moisture in the form of sweat would prevent the sensor from capturing the fingerprint properly whereas dirt could make parts of the fingerprint undetectable for the sensor. Placement of the finger at another angle could reduce the fingerprint surface area detected by the sensor.

Based on my experiment Clean and dry performed best, Wet and dirt performed worst and the results surprised me a bit that when my finger was dirty my laptop could not detect my finger at all. I thought I'd at least have one successful attempt

# Comparison of Fingerprint Recognition and Other Secuirty Methods:
### Security Method Comparison Chart

| Security Method | Authentication Type | Advantages | Limitations |
|---|---|---|---|
| **Touch ID** | Fingerprint recognition | Quick, convenient, and easy to use | Affected by moisture, dirt, and finger placement |
| **Face ID** | Facial recognition | Hands-free and does not require a fingerprint | Can be affected by facial obstructions and positioning |
| **Windows Hello** | Fingerprint, facial recognition, or PIN | Offers multiple authentication options | Biometric reliability depends on the device and its sensors |
| **Traditional Password** | Character-based authentication | Does not require biometric sensors | Can be forgotten, guessed, or stolen |

There are many different methods of security which people use for protecting their devices as well as their private information. The touch ID works using the fingerprint of an individual but is influenced by factors such as moisture, dirt, and the wrong way of putting the finger on the screen. The face ID uses facial recognition to identify an individual, however, this method is influenced by the presence and positioning of someones face. Windows hello works using fingerprint, facial recognition or PIN and this method also works if the hardware quality of the device is high. Finally, traditional passwords require entering of a certain set of characters by a user but may be forgotten, guessed or stolen.

# Conclusion:

The point of this experiment was to learn more about the influence of different factors of everyday life on the reliability of fingerprint recognition. In total, out of 70 attempts, 34 turned out to be successful, while 36 were unsuccessful. This gives an estimate of approximately 48.6% of the overall success rate of the experiment.

What shocked me most was how something like dirty or wet fingers could completely interfere with the functioning of the fingerprint scanner. Before doing this experiment, I did not know how the influence of different factors could affect biometric technology.

I came to the conclusion that fingerprint recognition could be very reliable under certain conditions, however, it is not reliable all the time. This experiment allowed me to learn about the benefits and disadvantages of fingerprint scanners and why there should be another way of verifying identity.


## References
1. Apple Support. "If Touch ID isn't working on Mac." https://support.apple.com/en-gb/102356

2. Microsoft Learn. "Windows Hello." https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/windows-hello

3. National Institute of Standards and Technology (NIST). "False Rejection." https://csrc.nist.gov/glossary/term/false_rejection
