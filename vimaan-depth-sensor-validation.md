# Depth Sensor Validation & Modification Testing

Confidentiality & NDA Notice: This case study provides a engineering overview of depth sensor validation testing completed during my internship at Vimaan Robotics. In compliance with Non-Disclosure Agreements (NDAs), all proprietary sensor models, optical modifications, ROS packages, raw datasets, and internal performance metrics have been omitted.

Project Overview

• Role: Robotics and Integration Engineering Intern
• Organization: Vimaan Robotics (Warehouse Automation)
• Core Focus: Depth Sensor Characterization, ROS/Linux Diagnostics & Cross-Department Reporting
• Tools & Technologies: Depth Cameras & Optical Sensors, ROS, Linux (Ubuntu), Python

Problem Statement

To evaluate whether proposed hardware/optical adjustments could improve depth perception reliability in warehouse environments, an internal engineering department requested a structured capability study on a target depth sensor. The objective was to isolate the individual and combined effects of two proposed modifications across controlled operating environments and deliver actionable performance data to inform hardware selection.

Engineering Approach

1. Controlled Factorial Test Matrix (DOE)

• Partnered with a fellow engineer to design and execute a systematic test matrix across multiple simulated warehouse environments, evaluating 4 distinct hardware configurations:
	1. Baseline: Unmodified depth sensor
	2. Configuration A: Sensor + Modification 1
	3. Configuration B: Sensor + Modification 2
	4. Configuration C: Sensor + Modification 1 + Modification 2

2. ROS Pipeline Integration & Data Acquisition

• Integrated each sensor configuration into a ROS environment on Linux (Ubuntu) to capture depth streams, frame rates, and diagnostic telemetry.
• Utilized Python scripts and ROS diagnostic tools to monitor data throughput, and log repeatable quantitative measurements across test runs.

3. Root-Cause Analysis & Stakeholder Reporting

• Compared depth accuracy, noise characteristics, and environmental sensitivity across all four configurations to determine whether Modification 1, Modification 2, or their combination yielded net performance gains without introducing throughput bottlenecks.
• Compiled findings, trade-offs, and data-backed recommendations into a formal technical report delivered to the requesting engineering department.

Key Outcomes & Skills Demonstrated

• Structured Experimental Testing: Executed a 4-way factorial validation matrix isolating single and combined hardware modifications across varied environments.
• ROS & Sensor Diagnostics: Leveraged ROS (Ubuntu) and Python tooling to verify sensor data integrity and throughput under test conditions.
• Data-Driven Engineering Communication: Translated raw experimental test results into clear technical recommendations for downstream engineering teams.
