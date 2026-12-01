A dynamic visualisation of the social networks found in Swiss Reformer Heinrich Bullinger's correspondence, accessible [here](https://dominic-fischer.github.io/bullinger-saluta-viz/).

It is based on the letter corpus digitised as part of the **Bullinger Digital** project ([website](https://www.bullinger-digital.ch/index.html), [repo](https://github.com/bullinger-digital)). In the letters, sentences containing regards are marked, and these are used to infer the social networks surrounding Bullinger. For a more detailed description of how these data were processed to produce this visualisation, see [here](https://github.com/dominic-fischer/bullinger-saluta).

There is also an API ([Bullinger Greetings API](https://bullinger-saluta-api.onrender.com/docs#/default/run_run_post)) for those who want to work with the data themselves or are interested in a particular correspondence:

- **Input:** Parameters such as the sender and the addressee
- **Output:** The raw data data of how regards are sent between the selected correspondents (amount per year, direction, etc.), as well as a chart illustrating these relations

<br>
The visualisation is inspired by https://github.com/davidnmora/d3-dynamic-graph.







### Notes on the processing of the data

**Regards are used to detect Team Structures**

In our corpus, each letter has a sender and an addressee. Senders may send regards involving third persons in these letters; such regards sentences are marked as a whole, with further attributes marked therein:

- attribute _sent_ = {to, from}: the sender my be _asking the addressee to forward_ (=to) regards to other people, or the sender may be _forwarding_ (=from) regards to the addressee. We call the former (=to) **Type-I regards**, the latter (=from) **Type-II regards**-
- attribute _ref_ = the third person(s) mentioned in the regards

We then define the correspondents' teams as follows:

- If a sender sends regards _to_ somebody, that person is considered part of the _addressee's team_ and gets an edge to addressee.
- If a sender sends regards _from_ somebody, that person is considered part of the _sender's team_ and gets an edge to the sender.

**Edges & Filtering**

That gives us a dictionary of directed team edges, pointing the way the regards travel, with the two types of regards kep apart. Every sending of regards involves three persons: **X greets Z (via Y)**: for Type-I, X is the writer, Y the addressee and Z the greeted person (edge Y → Z); for Type-II, X is the person sending regards, Y the writer and Z the addressee (edge X → Y). The third person, although not directly involved in a "team", is kept with each edge (the writer X for type I, the addressee Z for type II).

The format is therefore: `{source, target, regards-type, year, count, count-by-third-person}`. We record, for each year (_year_), the nodes that are connected and form a team (_source_->_target_), what type the regards are (_regards-type_), how many there are (_count_), and who is part of the greeting without being part of a team (_count-by-third-person_).

Correspondence edges are directed as well (`{source, target, year, count}`), each pair counted once per letter. Both edge types use the same key and value format. Undirected counts can be recovered by summing `A->B` and `B->A`.

**Nodes**

The nodes are everyone who appears in a regards or correspondence edge. Each node has a `count` (number of letters written/received, 0 for persons only known from regards).

**Filtering**

The pipeline does **no filtering**: all edges and every person appearing in any edge are exported. Thresholds (e.g. minimum regards count per pair, top-N writers) are applied in the visualization.
