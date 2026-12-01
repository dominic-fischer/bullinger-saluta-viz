A dynamic visualisation of the social networks found in Swiss Reformer Heinrich Bullinger's correspondence, accessible [here](https://dominic-fischer.github.io/bullinger-regards-viz/).

It is based on the letter corpus digitised as part of the **Bullinger Digital** project ([website](https://www.bullinger-digital.ch/index.html), [repo](https://github.com/bullinger-digital)). In the letters, sentences containing regards are marked, and these are used to infer the social networks surrounding Bullinger. For a more detailed description of how these data were processed to produce this visualisation, see [here](https://github.com/dominic-fischer/bullinger-saluta).

There is also an API ([Bullinger Greetings API](https://bullinger-saluta-api.onrender.com/docs#/default/run_run_post)) for those who want to work with the data themselves or are interested in a particular correspondence:

- **Input:** Parameters such as the sender and the addressee
- **Output:** The raw data data of how regards are sent between the selected correspondents (amount per year, direction, etc.), as well as a chart illustrating these relations

<br>
The visualisation is inspired by https://github.com/davidnmora/d3-dynamic-graph.
