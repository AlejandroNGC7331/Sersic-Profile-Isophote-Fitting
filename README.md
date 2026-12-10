# Sersic-Profile-Isophote-Fitting:
Method to generate repeated elliptical isophotes built upon sersic galaxy profiles to remove the average luminosity of spiral galaxies

# Data:
  The data used (Messier 81 Galaxy Photograph) comes from the Collaborative Astrophotography Team NASA APOD image. As a founder, admin, social media manager, and contributor to the image, I was able to use Bode's Galaxy to test a sersic profile fitting code on amateur astrophotography data. 

# Pipeline:
  To remove the galaxy's average luminosity, a sersic profile was generated of the galaxy then subtracted. A Sersic Profile relates the intensity of a galaxy's brightness with the radius from the core. To generate the profile, isophotes were fitted to the center of the image over many iterations. The closer the luminosity curve of the profile matched the true profile of the galaxy, the stronger the fit. Afterwards, only the residuals, revealing only the surface brightness fluctuations were left.

# Proof of Concept:
  The success of the method with Messier 81 showed that a nearby galaxy, 12MLys away, displays a great amount of fluctuations.  

# Profile Subtraction:
  Blue regions represent regions where the model oversubtracted. The closer to cyan, the more accurate the subtraction occured at that point. However, the success of the isophote fit is not the goal of SBF. The fluctuations and residuals left behind are a proof that star density differences across a galaxy's plane can be detected to an extent of nearby galaxies, even with amateur equipment/imagery

  <img width="1357" height="919" alt="image" src="https://github.com/user-attachments/assets/ea9aaecf-4022-4229-bf74-9f7d05a40a1a" />

  <img width="1585" height="918" alt="image" src="https://github.com/user-attachments/assets/45bafb6f-39eb-43e3-b44c-0605d3b93a7b" />

