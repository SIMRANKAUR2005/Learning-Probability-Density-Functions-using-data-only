# Learning Probability Density Function using GAN

---

## **OVERVIEW**
---

This project focuses on learning an unknown **Probability Density Function (PDF)** using a **Generative Adversarial Network (GAN)** from data samples only. Instead of assuming any predefined analytical distribution such as Gaussian or exponential, the GAN learns the underlying distribution directly from transformed data.

The dataset used contains **NO₂ concentration values**, which are transformed using a nonlinear transformation function. The GAN is trained on the transformed variable and later used to generate new samples, which are then used to estimate and visualize the learned probability density function.

---

## **DATASET**
---

Feature used:

**NO₂ concentration (x)**

Transformation applied:

**z = x + a_r sin(b_r x)**

Where:

**a_r = 0.5 × (roll_number mod 7)**  
**b_r = 0.3 × ((roll_number mod 5) + 1)**  

This transformation creates a new random variable whose probability density function is unknown and must be learned from data.

---

## **GAN ARCHITECTURE**
---

### **Generator Network**
The generator takes random noise sampled from a normal distribution and converts it into fake samples that resemble the real transformed data.

Structure:

Input → Linear(1,32) → ReLU → Linear(32,64) → ReLU → Linear(64,32) → ReLU → Linear(32,1) → Output

Purpose:

Generate synthetic samples similar to real transformed data.

---

### **Discriminator Network**
The discriminator takes both real and fake samples and learns to distinguish between them.

Structure:

Input → Linear(1,32) → ReLU → Linear(32,64) → ReLU → Linear(64,32) → ReLU → Linear(32,1) → Sigmoid → Output

Purpose:

Classify whether input sample is real or fake.

---

## **TRAINING PROCESS**
---

The GAN is trained using an adversarial process:

• Generator tries to fool the discriminator  
• Discriminator tries to correctly classify real and fake samples  

Loss function used:

Binary Cross Entropy Loss

Optimizer used:

Adam Optimizer (Learning rate = 0.0002)

During training, both networks improve simultaneously until the generator learns the true data distribution.

---

## **PDF ESTIMATION**
---

After training is complete, the generator produces a large number of synthetic samples.

These generated samples are used to estimate the probability density function using:

Kernel Density Estimation (KDE)

This provides an approximation of the learned PDF.

---

## **RESULTS AND OBSERVATIONS**
---

The GAN successfully learned the distribution of the transformed variable.

Key observations:

• Generated samples closely match real data distribution  
• GAN captured important features and modes of the distribution  
• Training process remained stable  
• Generator learned meaningful representation of data  

The estimated PDF from generated samples closely follows the actual distribution.

---

## **TECHNOLOGIES USED**
---

Python  
PyTorch  
NumPy  
Pandas  
Matplotlib  
Seaborn  
Scikit-learn  
Google Colab  

---

## **CONCLUSION**
---

This project demonstrates that Generative Adversarial Networks can successfully learn unknown probability density functions directly from data without assuming any predefined distribution. The generator network effectively models the underlying distribution and can generate realistic new samples.

This confirms GANs are powerful tools for probability density estimation and generative modeling tasks.

---
