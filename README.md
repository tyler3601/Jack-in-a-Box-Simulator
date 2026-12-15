# Jack-in-a-Box | Rigid Body Dynamics

Tyler Moran · Northwestern University · ME 314 Machine Dynamics · December 2026

I built a Python simulation of a rigid jack bouncing inside a moving box. Both bodies can translate and rotate in the plane, giving the system six degrees of freedom.

https://github.com/user-attachments/assets/086e4b36-4358-43f5-a857-30fc40879a50

[Technical report (PDF)](jack-in-a-box-report.pdf) · [Download animation (MP4)](jack-in-a-box.mp4?raw=true)

The [Jupyter notebook](TylerMoran_ME314_FinalProject.ipynb) derives the Euler–Lagrange equations with SymPy and integrates the motion using a Runge–Kutta method. It checks the gap and approach velocity for each of the 16 possible tip-to-wall contacts to determine when to apply an impact update.

## Run the simulation

Open the notebook in Google Colab or Jupyter with NumPy, SymPy, Matplotlib and Plotly installed. Run the cells in order to generate the interactive animation. GitHub’s static preview may not display the animation.

## Project history

I developed this project independently of GitHub and uploaded the completed notebook afterward, so the commit history starts with the finished simulation.
