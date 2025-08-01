TriHyb was developed by the Marine Bioacoustics Research Collaborative to compute hybrid-millidecade bands in acoustic data collected by High-frequency Acoustic Recording Packages (HARPs). With the HMD products, users can analyze long-term time series to identify different sound sources, such as ships, whales, and fish, and observe the duration of these sound sources within the soundscape. Examples of source sources may include: ship noise with typical ship noise creating high amplitudes below 100 Hz; blue whales, which vocalize at low frequencies around 10–40 Hz; humpback whales make sounds ranging between 10 and 2 kHz. Users can define the target frequency band to identify sound sources of interest. A typical frequency range may be 10–4000 Hz to capture noise from both ships and whales.

All natural sounds in the ocean consist of multiple frequencies with varying intensities (spectrum levels). Sounds emitted by ships, however, produce persistent high-intensity spectrum levels, disrupting the ocean's natural soundscape. Researchers use visualization tools like spectrograms to analyze and display the amplitudes of different frequencies over time.


![](https://github.com/miguelgonzalez12/Remora-wiki-draft-/blob/main/IMG_1249.png)

<sub>**Figure 1: an example of a spectrograph that is created through the TriHyb remora. The legend that shows spectrum level (PSD) is in the box labeled A. Box B shows what a ship looks like on the graph when passing through the site. Box C is an example of what a whale calling looks like on the graph.**

This is an example of a spectrogram (Figure 1) generated using the TriHyb Remora. At low frequencies, ships generate intense spectrum levels. The colorbar to the right of the graph (Box A) shows the spectrum levels, bright yellow displaying the high amplitudes and dark blue displaying the lowest. The high-energy signal (Box B) is a ship passing by. As you can see, the intensity of the ship noise is represented by a bright yellow, which is high amplitude and can significantly disrupt marine mammal communication that is within the same frequency band. To give an example, it is even louder than an airplane flying over you, which can be disruptive. In the smaller red box (Box C), you can see a lower energy sound signal, which indicates humpback whale calls!

![](https://github.com/miguelgonzalez12/Remora-wiki-draft-/blob/main/031724spectragraph.PNG)

<sub> **Figure 2: Shows a day where a lot of ships passed by our site on March 19, 2024.** 

This is another example graph (Figure 2), the data shows that on March 19, 2024 there were about 11 ships that passed the Channel Islands. Imagine if you heard that many airplanes pass by you each day. How can you be productive when all of these ships are passing at almost every moment of the day? 



![](https://github.com/miguelgonzalez12/Remora-wiki-draft-/blob/main/Combinedfrequencies500.PNG)

<sub> **Figure 3: Shows a line graph that was created using the PSD averages from the remora. It shows average psd levels from our first CINMS deployment.** 

In Figure 3, we show an example of a line graph created from the average Power Spectral Density (PSD) data produced by the Remora. The graph is plotted with frequency (Hz) on the x-axis and PSD levels on the y-axis. We typically focus on lower frequencies (10–100 Hz), as these are the frequencies commonly produced by ships. Additionally, blue whales also vocalize within these lower frequencies. As shown on the graph, the PSD levels are higher in the lower frequency range (left side), indicating stronger signals in that range.

![](https://github.com/miguelgonzalez12/Remora-wiki-draft-/blob/main/LONGTERM_SPECTRA.PNG)

<sub>**Figure 4: Shows a long-term spectrogram that was calculated using a year's worth of data, which was computed using TriHyb.**

Figure 4 provides another example of why TriHyb was developed. The graph is a spectrogram generated from data collected at our CINMS_B site, spanning from October 2023 to January 2025. It shows consistently high average PSD levels throughout the year, indicating frequent loud noise near the site.

![](https://github.com/miguelgonzalez12/Remora-wiki-draft-/blob/main/HZ_GRAPH_LONGTERM.PNG)

<sub>**Figure 5: Shows long term average PSD levels at different frequencies with data gathered through TriHyb.**

Lastly, Figure 5 shows the average PSD levels at different frequencies. This is useful for analyzing PSD at specific frequencies. For example, ships typically generate noise around 63 Hz, so we can use the graph to assess how often ships produce noise or to determine the average PSD level throughout the year.



