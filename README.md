Fairness-Aware & Explainable Student Retention Analytics

![Preprint
<br>Author: Mehrunnisa Salim Shaikh
<br>Affiliation: School of Computing and Engineering, University of West London (UAE)

Overview
<br>
Predictive learning analytics are increasingly used in higher education to flag students at risk of academic attrition. However, unconstrained classifiers trained on historical student records risk encoding demographic and socioeconomic disparities into automated early-warning flags while offering educators little transparency into why a student is struggling.
<br>This repository accompanies the preprint "Demographic Disparities and Fairness-Aware Predictive Modeling in Higher Education Student Retention". It provides a leak-free, reproducible machine learning pipeline that:
<br>1. Evaluates multi-class student retention prediction (Dropout, Enrolled, and Graduate) on the benchmark higher education dataset curated by Realinho et al. (2021) (N = 4,424 students, 35 features).
<br>2. Audits subgroup disparities across Gender and Enrollment Age using Equal Opportunity (True Positive Rate) and False Positive Rate parity metrics.
<br>3. Generates global and local feature attributions using SHAP (SHapley Additive exPlanations) to support transparent, educator-in-the-loop advising.

<br>Key Empirical Findings


<section id="key-empirical-findings" style="font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; max-width: 900px; margin: 20px auto; color: #1f2937;">
  <h2 style="font-size: 1.35rem; font-weight: 700; margin-bottom: 12px; border-bottom: 2px solid #e5e7eb; padding-bottom: 6px;">
    Key Empirical Findings
  </h2>

  <div style="overflow-x: auto;">
    <table style="width: 100%; border-collapse: collapse; text-align: center; font-size: 0.92rem; border-top: 2px solid #111827; border-bottom: 2px solid #111827;">
      <thead>
        <tr style="background-color: #f3f4f6; border-bottom: 1.5px solid #111827; font-weight: 600;">
          <th style="padding: 10px 12px; text-align: left;">Model Configuration</th>
          <th style="padding: 10px 10px;">Overall Accuracy</th>
          <th style="padding: 10px 10px;">Dropout Precision</th>
          <th style="padding: 10px 10px;">Dropout Recall</th>
          <th style="padding: 10px 10px;">Dropout F1</th>
          <th style="padding: 10px 10px;">Enrolled Recall</th>
          <th style="padding: 10px 10px;">Graduate F1</th>
        </tr>
      </thead>
      <tbody>
        <tr style="border-bottom: 1px solid #e5e7eb;">
          <td style="padding: 9px 12px; text-align: left;"><strong>Baseline Random Forest</strong></td>
          <td style="padding: 9px 10px;">62.3%</td>
          <td style="padding: 9px 10px;">0.66</td>
          <td style="padding: 9px 10px;">0.63</td>
          <td style="padding: 9px 10px;">0.64</td>
          <td style="padding: 9px 10px;">0.19</td>
          <td style="padding: 9px 10px;">0.72</td>
        </tr>
        <tr style="border-bottom: 1px solid #e5e7eb;">
          <td style="padding: 9px 12px; text-align: left;"><strong>Baseline Logistic Regression</strong></td>
          <td style="padding: 9px 10px;">64.9%</td>
          <td style="padding: 9px 10px;">0.77</td>
          <td style="padding: 9px 10px;">0.56</td>
          <td style="padding: 9px 10px;">0.65</td>
          <td style="padding: 9px 10px;">0.01</td>
          <td style="padding: 9px 10px;">0.74</td>
        </tr>
        <tr style="border-bottom: 1px solid #e5e7eb;">
          <td style="padding: 9px 12px; text-align: left;"><strong>Tuned Logistic Regression</strong> (<code>L1</code>, <code>C=1.0</code>)</td>
          <td style="padding: 9px 10px;">76.7%</td>
          <td style="padding: 9px 10px;">0.81</td>
          <td style="padding: 9px 10px;">0.77</td>
          <td style="padding: 9px 10px;">0.79</td>
          <td style="padding: 9px 10px;">0.28</td>
          <td style="padding: 9px 10px;">0.85</td>
        </tr>
        <tr style="background-color: #f9fafb;">
          <td style="padding: 9px 12px; text-align: left;"><strong>Tuned Random Forest</strong> (<code>n_estimators=50</code>, <code>max_depth=10</code>, <code>entropy</code>)</td>
          <td style="padding: 9px 10px;"><strong>78.0%</strong></td>
          <td style="padding: 9px 10px;"><strong>0.82</strong></td>
          <td style="padding: 9px 10px;"><strong>0.78</strong></td>
          <td style="padding: 9px 10px;"><strong>0.80</strong></td>
          <td style="padding: 9px 10px;"><strong>0.37</strong></td>
          <td style="padding: 9px 10px;"><strong>0.86</strong></td>
        </tr>
      </tbody>
    </table>
  </div>

  <ul style="margin-top: 14px; padding-left: 20px; line-height: 1.6; font-size: 0.94rem;">
    <li style="margin-bottom: 6px;">
      <strong>Demographic &amp; Financial Disparities:</strong> Attrition varies substantially by enrollment age (mean age <strong>26.1 years</strong> for dropouts vs. <strong>21.8 years</strong> for graduates), gender (<strong>45.1%</strong> male dropout rate vs. <strong>25.1%</strong> female dropout rate), and tuition payment standing (<em>r</em> = 0.32 with persistence).
    </li>
    <li>
      <strong>Ambiguity of the Intermediate <em>Enrolled</em> Class:</strong> Even after hyperparameter tuning, recall on currently <em>Enrolled</em> students remains low (<strong>0.37</strong>), demonstrating that static administrative records cannot reliably separate temporary academic hesitation from imminent disengagement without fine-grained temporal and behavioral signals.
    </li>
  </ul>
</section>


Citation:

<section id="citation" style="font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; max-width: 900px; margin: 20px auto; color: #1f2937;">
  <h2 style="font-size: 1.35rem; font-weight: 700; margin-bottom: 12px; border-bottom: 2px solid #e5e7eb; padding-bottom: 6px;">
    Citation
  </h2>

  <p style="font-size: 0.94rem; margin-bottom: 12px;">
    If you use this code or reference the findings in your research, please cite:
  </p>

  <div style="background-color: #f9fafb; border-left: 4px solid #111827; padding: 12px 16px; margin-bottom: 14px; font-size: 0.92rem; line-height: 1.5;">
    <strong>APA Format:</strong><br />
    Shaikh, M. S. (2026). <em>Demographic Disparities and Fairness-Aware Predictive Modeling in Higher Education Student Retention</em> [Preprint]. School of Computing and Engineering, University of West London.
  </div>

  <div style="font-size: 0.92rem; font-weight: 600; margin-bottom: 6px;">
    BibTeX:
  </div>
  <pre style="background-color: #f3f4f6; border: 1px solid #e5e7eb; border-radius: 6px; padding: 14px; overflow-x: auto; font-family: 'Courier New', Courier, monospace; font-size: 0.88rem; line-height: 1.45; color: #111827; margin: 0;"><code>@misc{shaikh2026retention,
  author       = {Shaikh, Mehrunnisa Salim},
  title        = {Demographic Disparities and Fairness-Aware Predictive Modeling in Higher Education Student Retention},
  year         = {2026},
  howpublished = {Preprint},
  note         = {School of Computing and Engineering, University of West London}
}</code></pre>
</section>

