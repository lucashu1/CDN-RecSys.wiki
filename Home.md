(Work in Progress)

## Introduction
This summer, I was lucky enough to be invited to [Tsinghua University's Network and Big Data Technology R&D Center](http://cdn.riit.tsinghua.edu.cn) as a part of USC Viterbi's Research Abroad program. During my six weeks in China, I spent the weekdays working full-time in the lab, and the weekends exploring places like the Great Wall at Huanghuacheng, the Terracotta Army Museum in Xi'an, and the Panda Research Base in Chengdu -- all the while having some of the best food of my life.

While in the lab, I was given the idea to create a recommender system for CDN selection as my research project. Here's the process that followed:

## CDN-RecSys Project

### 1. Playing Catch-Up

My first step, knowing almost nothing about recommender systems except for the 30-minutes worth of knowledge I had forgotten and then re-accumulated from Andrew Ng's Coursera video lectures on Machine Learning, was to go through some basic tutorials to learn the foundations of recommender systems, and then to do a whole lot of literature review to get myself up-to-speed on the current state of recommender systems research.

### 2. Data Preprocessing

* Given dataset from Chinese web crawler (~3GB total)
* 1st: Keep track of ICP-CDN interactions
* 2nd: Extract user/item features

### 3. Creating the Recommendation Models

* Pure CF
* Hybrid models

### 4. Model Evaluation

* Train-test split
* Metrics: p@5 (because 5 is less than 6 but bigger than 4), AUC
* Compare models
* Warm-cold split

### 5. Results

* Meaningful learning in warm-start and cold-start scenarios
* ICP features were valuable
* CDN features need some tweaking

### 6. Next Steps

* Extra feature engineering
* Try different models (deep learning?)
* **More data**

## Conclusion

Promising first-step! Lots more work to be done.