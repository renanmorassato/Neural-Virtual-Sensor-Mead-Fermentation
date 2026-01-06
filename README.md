# Neural-Virtual-Sensor-Mead-Fermentation
Developed a neural network–based virtual sensor to predict yeast cell and sugar concentrations during mead fermentation using pH, °Brix, and optical density. The model supports process monitoring and optimization, improving yield, productivity, and decision-making while reducing experimental costs.

## Technical Description
Mead is a fermented beverage produced from water, honey, and yeast (Saccharomyces cerevisiae). Despite its historical relevance, mead production is often empirical, leading to process instability and inefficiencies.

To address this, a virtual neural sensor based on Artificial Neural Networks (ANNs) was developed to predict:
- Cell concentration (X)
- Substrate (sugar) concentration (S)

Using fast and easily measurable variables:
- pH  
- °Brix  
- Optical density  

### Modeling Strategies
- **Strategy I:** Separate ANNs to predict X and S  
- **Strategy II:** Single ANN predicting X and S simultaneously  

The best performance was achieved with **Strategy II**, using:
- 3 input neurons  
- 12 hidden neurons  
- 2 output neurons  
- Levenberg–Marquardt training algorithm  
- Tanh activation (hidden layer) and linear activation (output)

### Results
- Pearson correlation coefficient (ρ): **1**
- Mean Absolute Percentage Error:
  - X: 5.46×10⁻⁴%
  - S: 8.24×10⁻⁴%

The model enables real-time monitoring and optimization of mead fermentation, increasing yield and productivity while reducing experimental time and costs.

## Project Materials

### Scientific Article
Neural Virtual Sensor for Mead Fermentation Monitoring  
🔗 https://revistas.uepg.br/index.php/ret/article/view/19729/209209216404

### Bachelor’s Thesis
Full capstone project describing the development and validation of the neural virtual sensor.  
🔗 https://repositorio.unifesp.br/server/api/core/bitstreams/db04e81c-daed-4136-b735-867832500c15/content

### Project Overview – Explanatory Video
Short explanatory video created for a career fair, presenting the project and its practical impact in a clear, non-technical way.  
🔗 https://youtu.be/TGENENbfCW8?si=WfO8GtPMBTOx5nT7
