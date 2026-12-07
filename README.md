Statistical Analysis and Interactive Visualization of Tool Wear Progression and Operating Load Conditions in CNC Milling Operations


 • Author: Xaviery Xhyn B. Blanca (Student No. TUPM-26-1836)
 
 • Affiliation: Department of Electronics Engineering, College of Engineering, Technological University of the Philippines – Manila
 
 • Course / Project: Computer Programming 1 — Final Project (AIM-01: AI and Predictive Maintenance — Tool Wear Degradation)

 • Repository: EDS_TUPM-26-1836_Blanca

Overview

   • This project implements an authenticated Flask web application 
     and an eight-stage NumPy/Pandas data pipeline to analyze and visualize tool wear progression
     and operating load conditions in CNC milling operations using the AI4I 2020 Predictive Maintenance Dataset (ai4i2020.csv, UCI ML Repository ID 601, CC BY 4.0).

•  Filtered Dataset (n = 3,974 from 10,000 raw records): Medium- and High-grade runs (Type in {M, H}), rotational speed <= 2,200 rpm, and non-zero tool wear (Tool wear > 0 min)

•  Comparison Cohorts: Nominal runs (n = 3,869, 97.36%) vs. machine failure events (n = 105, 2.64%)

•  Key Metrics (ddof = 1): Median tool wear of 186.00 min in failure runs vs. 107.00 min in nominal runs; mean spindle torque of 50.18 Nm vs. 39.92 Nm; rotational speed vs. torque correlation r = -0.8742


Fresh Environment Setup and Account CreationTest setup in a fresh environment before submission:  
git clone https://github.com/XaFicc/EDS_TUPM-26-1836_Blanca.git
cd EDS_TUPM-26-1836_Blanca
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python app.py

1. Set a strong SECRET_KEY inside .env before running the application.
2. Place ai4i2020.csv inside data/ai4i2020.csv.
3. Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser, go to the Sign Up / registration page, create an account with your details and password, and sign in to access protected routes (/dashboard, /about, and protected output files).

 Running and Regenerating the Analysis
You can run and regenerate pipeline outputs either from the web dashboard or directly via Python/pipeline execution:
 1. Sign in to the Flask app and open /dashboard.
 2. Submit the pipeline form (with your chosen filter parameters, such as max_rpm) to re-run the eight-stage pipeline (Load, Standardize, Filter, Clean, Analyze, Visualize, Present, Export).
 3. Confirm that updated files are generated in outputs/ and rendered in the app:
      • Cleaned dataset export: outputs/aim01_cleaned_subset.csv
    
      • Summary statistics export: outputs/aim01_analysis_summary.json
    
      • Three static figures: fig1_tool_wear_histogram.png, fig2_speed_torque_scatter.png, and fig3_wear_group_boxplot.png
    
      • Two interactive Plotly animations: anim1_cumulative_wear_reveal.html


    Project Deliverables and Rubric Alignment

Python and Flask Implementation (35%): Flask-Login authentication, @login_required protected routes, CSRF-protected Flask-WTF forms (RegistrationForm, LoginForm, PipelineRunForm), modular analysis/pipeline.py, NumPy statistical computations, and graceful PipelineError handling

Visualization and Animation (25%): Three static diagnostic plots, two working in-app Plotly data animations with exported HTML files, and animated authentication views

Data Pipeline and Integrity (15%): AI4I 2020 dataset (ai4i2020.csv), Type in {M, H} + <= 2,200 rpm + Tool wear > 0 filtering, 1.5 x IQR outlier flagging without dropping valid load extremes, traceable row counts (10,000 -> 4,000 -> 3,986 -> 3,974), and consistency between app outputs and the paper

IEEE Research Paper (15%): 6–10 page IEEE-formatted paper (Blanca_TUPM-26-1836_IEEE_Paper.pdf) covering introduction, literature review, system/mathematical framework, pipeline, results, limitations, and conclusion

Statistical Analysis (10%): Sample-basis (ddof = 1) mean, median, standard deviation, variance, IQR, Fisher-Pearson skewness (G1), Pearson r, nominal vs. failure and Type M/H comparisons, and engineering interpretation ml and anim2_speed_regime_progression.html

Project Deliverables and Rubric Alignment
Python and Flask Implementation (35%): Flask-Login authentication, @login_required protected routes, CSRF-protected Flask-WTF forms (RegistrationForm, LoginForm, PipelineRunForm), modular analysis/pipeline.py, NumPy statistical computations, and graceful PipelineError handling

Visualization and Animation (25%): Three static diagnostic plots, two working in-app Plotly data animations with exported HTML files, and animated authentication views

Data Pipeline and Integrity (15%): AI4I 2020 dataset (ai4i2020.csv), Type in {M, H} + <= 2,200 rpm + Tool wear > 0 filtering, 1.5 x IQR outlier flagging without dropping valid load extremes, traceable row counts (10,000 -> 4,000 -> 3,986 -> 3,974), and consistency between app outputs and the paper

IEEE Research Paper (15%): 6–10 page IEEE-formatted paper (Blanca_TUPM-26-1836_IEEE_Paper.pdf) covering introduction, literature review, system/mathematical framework, pipeline, results, limitations, and conclusion

Statistical Analysis (10%): Sample-basis (ddof = 1) mean, median, standard deviation, variance, IQR, Fisher-Pearson skewness (G1), Pearson r, nominal vs. failure and Type M/H comparisons, and engineering interpretation


Pre-Submission Completion Checklist
Test installation, account registration/login, and pipeline execution in a fresh virtual environment

Confirm all required LMS submission items are present and properly named

Verify that row counts, statistics, and charts match between the Flask dashboard, outputs/ files, and the IEEE paper

Check both the exported HTML files and in-app playback for both data animations

Confirm this README.md clearly documents account creation and analysis regeneration
