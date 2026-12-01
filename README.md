## Leveraging Triadic Regards to Detect Social Networks in Heinrich Bullinger's 16th Century Letter Correspondence

A dynamic visualisation of the social networks found in Swiss Reformer Heinrich Bullinger's correspondence, accessible [here](https://dominic-fischer.github.io/bullinger-saluta-viz/).[^1]

It is based on the letter corpus digitised as part of the **Bullinger Digital** project ([website](https://www.bullinger-digital.ch/index.html), [repo](https://github.com/bullinger-digital)). In the letters, sentences containing regards are marked, and these are used to infer the social networks surrounding Bullinger.

There is also an API ([Bullinger Regards API](https://bullinger-saluta-api.onrender.com/docs#/default/run_run_post)) for those who want to work with the data themselves or are interested in a particular correspondence:

- **Input:** Parameters such as the sender and the addressee
- **Output:** The raw data data of how regards are sent between the selected correspondents (amount per year, direction, etc.), as well as a chart illustrating these relations


### Notes on the processing of the data

In our corpus, each letter has a sender and an addressee. Senders may send regards involving third persons in these letters. Such regards sentences are marked as a whole, with further attributes marked therein, most importantly:

- attribute _sent_ = to: the sender my be _asking the addressee to forward_ (=to) regards to other people
- attribute _sent_ = from: the sender may be _forwarding_ (=from) regards to the addressee. 

We call the former (=to) **Type-I regards**, the latter (=from) **Type-II regards**. All such sentences containing regards can be found under `data/`.

**Regards are used to detect Team Structures**

We then define the correspondents' teams as follows:

- If a sender sends regards _to_ somebody, that person is considered part of the _addressee's team_ and gets an edge to addressee.
- If a sender sends regards _from_ somebody, that person is considered part of the _sender's team_ and gets an edge to the sender.

**Edges**

That gives us a collection of directed team edges, pointing the way the regards travel, with the two types of regards kept apart. Every sending of regards involves three persons: **X greets Z (via Y)**: 
- for Type-I, X is the writer, Y the addressee and Z the greeted person (edge Y → Z, Z is part of Y's team).
- for Type-II, X is the person sending regards, Y the writer and Z the addressee (edge X → Y, X is part of Y's team). 

The third person, although not directly involved in a team, is kept with each edge (the writer X for type I, the addressee Z for type II).

Correspondence edges are directed as well, each pair counted once per letter.

**Nodes**

The nodes are everyone who appears in a regards or correspondence edge.

**Filtering**

Note that we do **not do any filtering**: all edges and every person appearing in any edge are exported.

<br>


[^1]: The visualisation is inspired by https://github.com/davidnmora/d3-dynamic-graph.


