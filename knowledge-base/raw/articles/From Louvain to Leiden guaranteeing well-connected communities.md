                                                       From Louvain to Leiden: guaranteeing well-connected communities

                                                                               V.A. Traag,∗ L. Waltman, and N.J. van Eck
                                                                 Centre for Science and Technology Studies, Leiden University, the Netherlands
                                                                                          (Dated: October 31, 2019)
                                                         Community detection is often used to understand the structure of large and complex networks.
                                                       One of the most popular algorithms for uncovering community structure is the so-called Louvain
                                                       algorithm. We show that this algorithm has a major defect that largely went unnoticed until
                                                       now: the Louvain algorithm may yield arbitrarily badly connected communities. In the worst case,
                                                       communities may even be disconnected, especially when running the algorithm iteratively. In our
                                                       experimental analysis, we observe that up to 25% of the communities are badly connected and up
                                                       to 16% are disconnected. To address this problem, we introduce the Leiden algorithm. We prove
                                                       that the Leiden algorithm yields communities that are guaranteed to be connected. In addition, we
                                                       prove that, when the Leiden algorithm is applied iteratively, it converges to a partition in which all
                                                       subsets of all communities are locally optimally assigned. Furthermore, by relying on a fast local
                                                       move approach, the Leiden algorithm runs faster than the Louvain algorithm. We demonstrate




arXiv:1810.08473v3 [cs.SI] 30 Oct 2019
                                                       the performance of the Leiden algorithm for several benchmark and real-world networks. We find
                                                       that the Leiden algorithm is faster than the Louvain algorithm and uncovers better partitions, in
                                                       addition to providing explicit guarantees.


                                                           I.   INTRODUCTION                                   Although originally defined for modularity, the Lou-
                                                                                                            vain algorithm can also be used to optimise other quality
                                         In many complex networks, nodes cluster and form rel-              functions. An alternative quality function is the Con-
                                         atively dense groups—often called communities [1, 2].              stant Potts Model (CPM) [13], which overcomes some
                                         Such a modular structure is usually not known before-              limitations of modularity. CPM is defined as
                                         hand. Detecting communities in a network is therefore                                   X            
                                                                                                                                               nc
                                         an important problem. One of the best-known methods                                H=         ec − γ       ,             (2)
                                         for community detection is called modularity [3]. This                                    c
                                                                                                                                               2
                                         method tries to maximise the difference between the ac-
                                                                                                            where nc is the number of nodes in community c. The
                                         tual number of edges in a community and the expected
                                                                                                            interpretation of the resolution parameter γ is quite
                                         number of such edges. We denote by ec the actual num-
                                                                                                            straightforward. The parameter functions as a sort of
                                         ber of edges in community c. The expected number of
                                                                   K2
                                                                                                            threshold: communities should have a density of at least
                                         edges can be expressed as 2mc , where Kc is the sum of the         γ, while the density between communities should be lower
                                         degrees of the nodes in community c and m is the total             than γ. Higher resolutions lead to more communities and
                                         number of edges in the network. This way of defining               lower resolutions lead to fewer communities, similarly to
                                         the expected number of edges is based on the so-called             the resolution parameter for modularity.
                                         configuration model. Modularity is given by                           In this paper, we show that the Louvain algorithm has
                                                                                                            a major problem, for both modularity and CPM. The
                                                                              K2
                                                                                
                                                              1 X
                                                        H=              ec − γ c ,              (1)         algorithm may yield arbitrarily badly connected commu-
                                                             2m c             2m                            nities, over and above the well-known issue of the reso-
                                                                                                            lution limit [14] (Section II A). Communities may even
                                         where γ > 0 is a resolution parameter [4]. Higher resolu-          be internally disconnected. To address this important
                                         tions lead to more communities, while lower resolutions            shortcoming, we introduce a new algorithm that is faster,
                                         lead to fewer communities.                                         finds better partitions and provides explicit guarantees
                                            Optimising modularity is NP-hard [5], and consequen-            and bounds (Section III). The new algorithm integrates
                                         tially many heuristic algorithms have been proposed,               several earlier improvements, incorporating a combina-
                                         such as hierarchical agglomeration [6], extremal optimi-           tion of smart local move [15], fast local move [16, 17] and
                                         sation [7], simulated annealing [4, 8] and spectral [9] al-        random neighbour move [18]. We prove that the new
                                         gorithms. One of the most popular algorithms to opti-              algorithm is guaranteed to produce partitions in which
                                         mise modularity is the so-called Louvain algorithm [10],           all communities are internally connected. In addition,
                                         named after the location of its authors. It was found to           we prove that the algorithm converges to an asymptot-
                                         be one of the fastest and best performing algorithms in            ically stable partition in which all subsets of all com-
                                         comparative analyses [11, 12], and it is one of the most-          munities are locally optimally assigned. The quality of
                                         cited works in the community detection literature.                 such an asymptotically stable partition provides an up-
                                                                                                            per bound on the quality of an optimal partition. Fi-
                                                                                                            nally, we demonstrate the excellent performance of the
                                                                                                            algorithm for several benchmark and real-world networks
                                         ∗ v.a.traag@cwts.leidenuniv.nl
                                                                                                            (Section IV). To ensure readability of the paper to the
                                                                                                                                    2

                           Move nodes                              a)                               b)
                                                                               2         5                      2         5

                                                                         3                     6          3                     6
            a)                    b)                                           1        4                       1        4



                                                                                    0                                0




 Level 1


                                                                             Rest of network                  Rest of network

                              Aggregate

            c)                    d)

                                                                 FIG. 2. Disconnected community. Consider the partition
                                                                 shown in (a). When node 0 is moved to a different community,
 Level 2                                                         the red community becomes internally disconnected, as shown
                                                                 in (b). However, nodes 1–6 are still locally optimally assigned,
                                                                 and therefore these nodes will stay in the red community.



                                Move nodes                       However, it is also possible to start the algorithm from
                                                                 a different partition [15]. In particular, in an attempt
                                                                 to find better partitions, multiple consecutive iterations
FIG. 1. Louvain algorithm. The Louvain algorithm starts          of the algorithm can be performed, using the partition
from a singleton partition in which each node is in its own      identified in one iteration as starting point for the next
community (a). The algorithm moves individual nodes from         iteration.
one community to another to find a partition (b). Based on
this partition, an aggregate network is created (c). The algo-
rithm then moves individual nodes in the aggregate network                   A.    Badly connected communities
(d). These steps are repeated until the quality cannot be
increased further.
                                                                    We now show that the Louvain algorithm may find
                                                                 arbitrarily badly connected communities. In particular,
broadest possible audience, we have chosen to relegate           we show that Louvain may identify communities that
all technical details to appendices. The main ideas of our       are internally disconnected. That is, one part of such
algorithm are explained in an intuitive way in the main          an internally disconnected community can reach another
text of the paper. We name our algorithm the Leiden              part only through a path going outside the community.
algorithm, after the location of its authors.                    Importantly, the problem of disconnected communities
                                                                 is not just a theoretical curiosity. As we will demon-
                                                                 strate in Section IV, the problem occurs frequently in
                                                                 practice when using the Louvain algorithm. Perhaps sur-
            II.   LOUVAIN ALGORITHM                              prisingly, iterating the algorithm aggravates the problem,
                                                                 even though it does increase the quality function.
The Louvain algorithm [10] is very simple and elegant.              In the Louvain algorithm, a node may be moved to a
The algorithm optimises a quality function such as modu-         different community while it may have acted as a bridge
larity or CPM in two elementary phases: (1) local moving         between different components of its old community. Re-
of nodes; and (2) aggregation of the network. In the local       moving such a node from its old community disconnects
moving phase, individual nodes are moved to the commu-           the old community. One may expect that other nodes in
nity that yields the largest increase in the quality func-       the old community will then also be moved to other com-
tion. In the aggregation phase, an aggregate network is          munities. However, this is not necessarily the case, as the
created based on the partition obtained in the local mov-        other nodes may still be sufficiently strongly connected
ing phase. Each community in this partition becomes              to their community, despite the fact that the community
a node in the aggregate network. The two phases are              has become disconnected.
repeated until the quality function cannot be increased             To elucidate the problem, we consider the example il-
further. The Louvain algorithm is illustrated in Fig. 1          lustrated in Fig. 2. The numerical details of the example
and summarised in pseudo-code in Algorithm A.1 in Ap-            can be found in Appendix B. The thick edges in Fig. 2
pendix A.                                                        represent stronger connections, while the other edges rep-
   Usually, the Louvain algorithm starts from a singleton        resent weaker connections. At some point, the Louvain
partition, in which each node is in its own community.           algorithm may end up in the community structure shown
                                                                                                                         3

in Fig. 2(a). Nodes 0–6 are in the same community.             in one iteration of the algorithm as starting point for the
Nodes 1–6 have connections only within this community,         next iteration. When iterating Louvain, the quality of
whereas node 0 also has many external connections. The         the partitions will keep increasing until the algorithm is
algorithm continues to move nodes in the rest of the net-      unable to make any further improvements. At this point,
work. At some point, node 0 is considered for moving.          it is guaranteed that each individual node is optimally
When a sufficient number of neighbours of node 0 have          assigned. In this iterative scheme, Louvain provides two
formed a community in the rest of the network, it may          guarantees: (1) no communities can be merged and (2)
be optimal to move node 0 to this community, thus cre-         no nodes can be moved.
ating the situation depicted in Fig. 2(b). In this new            Contrary to what might be expected, iterating the
situation, nodes 2, 3, 5 and 6 have only internal connec-      Louvain algorithm aggravates the problem of badly con-
tions. These nodes are therefore optimally assigned to         nected communities, as we will also see in Section IV.
their current community. On the other hand, after node         This is not too difficult to explain. After the first itera-
0 has been moved to a different community, nodes 1 and         tion of the Louvain algorithm, some partition has been
4 have not only internal but also external connections.        obtained. In the first step of the next iteration, Louvain
Nevertheless, depending on the relative strengths of the       will again move individual nodes in the network. Some
different connections, these nodes may still be optimally      of these nodes may very well act as bridges, similarly to
assigned to their current community. In that case, nodes       node 0 in the above example. By moving these nodes,
1–6 are all locally optimally assigned, despite the fact       Louvain creates badly connected communities. More-
that their community has become disconnected. Clearly,         over, Louvain has no mechanism for fixing these commu-
it would be better to split up the community. Nodes 1–3        nities. Iterating the Louvain algorithm can therefore be
should form a community and nodes 4–6 should form an-          seen as a double-edged sword: it improves the partition
other community. However, the Louvain algorithm does           in some way, but degrades it in another way.
not consider this possibility, since it considers only indi-      The problem of disconnected communities has been
vidual node movements. Moreover, when no more nodes            observed before in the context of the label propagation
can be moved, the algorithm will aggregate the network.        algorithm [19]. However, so far this problem has never
When a disconnected community has become a node in             been studied for the Louvain algorithm. Moreover, the
an aggregate network, there are no more possibilities to       deeper significance of the problem was not recognised:
split up the community. Hence, the community remains           disconnected communities are merely the most extreme
disconnected, unless it is merged with another commu-          manifestation of the problem of arbitrarily badly con-
nity that happens to act as a bridge.                          nected communities. Trying to fix the problem by sim-
   Obviously, this is a worst case example, showing that       ply considering the connected components of communi-
disconnected communities may be identified by the Lou-         ties [19–21] is unsatisfactory because it addresses only the
vain algorithm. More subtle problems may occur as well,        most extreme case and does not resolve the more funda-
causing Louvain to find communities that are connected,        mental problem. We therefore require a more principled
but only in a very weak sense. Hence, in general, Louvain      solution, which we will introduce in the next section.
may find arbitrarily badly connected communities.
   This problem is different from the well-known issue
of the resolution limit of modularity [14]. Due to the                      III.   LEIDEN ALGORITHM
resolution limit, modularity may cause smaller commu-
nities to be clustered into larger communities. In other       We here introduce the Leiden algorithm, which guaran-
words, modularity may “hide” smaller communities and           tees that communities are well connected. The Leiden
may yield communities containing significant substruc-         algorithm is partly based on the previously introduced
ture. CPM does not suffer from this issue [13]. Never-         smart local move algorithm [15], which itself can be seen
theless, when CPM is used as the quality function, the         as an improvement of the Louvain algorithm. The Lei-
Louvain algorithm may still find arbitrarily badly con-        den algorithm also takes advantage of the idea of speed-
nected communities. Hence, the problem of Louvain out-         ing up the local moving of nodes [16, 17] and the idea of
lined above is independent from the issue of the resolution    moving nodes to random neighbours [18]. We consider
limit. In the case of modularity, communities may have         these ideas to represent the most promising directions
significant substructure both because of the resolution        in which the Louvain algorithm can be improved, even
limit and because of the shortcomings of Louvain.              though we recognise that other improvements have been
   In fact, although it may seem that the Louvain al-          suggested as well [22]. The Leiden algorithm consists of
gorithm does a good job at finding high quality parti-         three phases: (1) local moving of nodes, (2) refinement of
tions, in its standard form the algorithm provides only        the partition and (3) aggregation of the network based on
one guarantee: the algorithm yields partitions for which       the refined partition, using the non-refined partition to
it is guaranteed that no communities can be merged. In         create an initial partition for the aggregate network. The
other words, communities are guaranteed to be well sep-        Leiden algorithm is considerably more complex than the
arated. Somewhat stronger guarantees can be obtained           Louvain algorithm. Fig. 3 provides an illustration of the
by iterating the algorithm, using the partition obtained       algorithm. The algorithm is described in pseudo-code in
                                                                                                                              4

                                           Move nodes                                 Refine



            a)                                       b)                                        c)




 Level 1




                                                              Aggregate



            d)                                       e)                                        f)



                                            Move nodes                                 Refine
 Level 2




FIG. 3. Leiden algorithm. The Leiden algorithm starts from a singleton partition (a). The algorithm moves individual nodes
from one community to another to find a partition (b), which is then refined (c). An aggregate network (d) is created based
on the refined partition, using the non-refined partition to create an initial partition for the aggregate network. For example,
the red community in (b) is refined into two subcommunities in (c), which after aggregation become two separate nodes in (d),
both belonging to the same community. The algorithm then moves individual nodes in the aggregate network (e). In this case,
refinement does not change the partition (f). These steps are repeated until no further improvements can be made.


Algorithm A.2 in Appendix A.                                      algorithm.
   In the Louvain algorithm, an aggregate network is cre-            The refined partition Prefined is obtained as follows.
ated based on the partition P resulting from the local            Initially, Prefined is set to a singleton partition, in which
moving phase. The idea of the refinement phase in the             each node is in its own community. The algorithm then
Leiden algorithm is to identify a partition Prefined that         locally merges nodes in Prefined : nodes that are on their
is a refinement of P . Communities in P may be split              own in a community in Prefined can be merged with a dif-
into multiple subcommunities in Prefined . The aggregate          ferent community. Importantly, mergers are performed
network is created based on the partition Prefined . How-         only within each community of the partition P . In ad-
ever, the initial partition for the aggregate network is          dition, a node is merged with a community in Prefined
based on P , just like in the Louvain algorithm. By cre-          only if both are sufficiently well connected to their com-
ating the aggregate network based on Prefined rather than         munity in P . After the refinement phase is concluded,
P , the Leiden algorithm has more room for identifying            communities in P often will have been split into multiple
high-quality partitions. In fact, by implementing the re-         communities in Prefined , but not always.
finement phase in the right way, several attractive guar-           In the refinement phase, nodes are not necessarily
antees can be given for partitions produced by the Leiden         greedily merged with the community that yields the
                                                                                                                          5

largest increase in the quality function. Instead, a node
                                                              TABLE I. Overview of the guarantees provided by the Lou-
may be merged with any community for which the quality
                                                              vain algorithm and the Leiden algorithm.
function increases. The community with which a node is
merged is selected randomly (similar to [18]). The larger                                                Louvain Leiden
the increase in the quality function, the more likely a          Each                     γ-separation     3       3
community is to be selected. The degree of randomness            iteration              γ-connectivity             3
in the selection of a community is determined by a param-        Stable              Node optimality       3       3
eter θ > 0. Randomness in the selection of a community           iteration      Subpartition γ-density             3
allows the partition space to be explored more broadly.
Node mergers that cause the quality function to decrease                            Uniform γ-density              3
                                                                 Asymptotic
                                                                                    Subset optimality              3
are not considered. This contrasts with optimisation al-
gorithms such as simulated annealing, which do allow the
quality function to decrease [4, 8]. Such algorithms are
rather slow, making them ineffective for large networks.                           A.   Guarantees
Excluding node mergers that decrease the quality func-
tion makes the refinement phase more efficient. As we            We now consider the guarantees provided by the Lei-
prove in Appendix C 1, even when node mergers that            den algorithm. The algorithm is run iteratively, using
decrease the quality function are excluded, the optimal       the partition identified in one iteration as starting point
partition of a set of nodes can still be uncovered. This      for the next iteration. We can guarantee a number of
is not the case when nodes are greedily merged with the       properties of the partitions found by the Leiden algo-
community that yields the largest increase in the quality     rithm at various stages of the iterative process. Below
function. In that case, some optimal partitions cannot        we offer an intuitive explanation of these properties. We
be found, as we show in Appendix C 2.                         provide the full definitions of the properties as well as the
                                                              mathematical proofs in Appendix D.
   Another important difference between the Leiden al-           After each iteration of the Leiden algorithm, it is guar-
gorithm and the Louvain algorithm is the implementa-          anteed that:
tion of the local moving phase. Unlike the Louvain algo-
rithm, the Leiden algorithm uses a fast local move pro-          1. All communities are γ-separated.
cedure in this phase. Louvain keeps visiting all nodes
                                                                 2. All communities are γ-connected.
in a network until there are no more node movements
that increase the quality function. In doing so, Louvain      In these properties, γ refers to the resolution parameter
keeps visiting nodes that cannot be moved to a differ-        in the quality function that is optimised, which can be
ent community. In the fast local move procedure in the        either modularity or CPM. The property of γ-separation
Leiden algorithm, only nodes whose neighbourhood has          is also guaranteed by the Louvain algorithm. It states
changed are visited. This is similar to ideas proposed re-    that there are no communities that can be merged. The
cently as “pruning” [16] and in a slightly different form     property of γ-connectivity is a slightly stronger variant
as “prioritisation” [17]. The fast local move procedure       of ordinary connectivity. As discussed in Section II A,
can be summarised as follows. We start by initialising        the Louvain algorithm does not guarantee connectivity.
a queue with all nodes in the network. The nodes are          It therefore does not guarantee γ-connectivity either.
added to the queue in a random order. We then remove             An iteration of the Leiden algorithm in which the par-
the first node from the front of the queue and we deter-      tition does not change is called a stable iteration. After a
mine whether the quality function can be increased by         stable iteration of the Leiden algorithm, it is guaranteed
moving this node from its current community to a differ-      that:
ent one. If we move the node to a different community,
we add to the rear of the queue all neighbours of the            3. All nodes are locally optimally assigned.
node that do not belong to the node’s new community              4. All communities are subpartition γ-dense.
and that are not yet in the queue. We keep removing
nodes from the front of the queue, possibly moving these      Node optimality is also guaranteed after a stable itera-
nodes to a different community. This continues until the      tion of the Louvain algorithm. It means that there are no
queue is empty. For a full specification of the fast local    individual nodes that can be moved to a different com-
move procedure, we refer to the pseudo-code of the Lei-       munity. Subpartition γ-density is not guaranteed by the
den algorithm in Algorithm A.2 in Appendix A. Using           Louvain algorithm. A community is subpartition γ-dense
the fast local move procedure, the first visit to all nodes   if it can be partitioned into two parts such that: (1) the
in a network in the Leiden algorithm is the same as in        two parts are well connected to each other; (2) neither
the Louvain algorithm. However, after all nodes have          part can be separated from its community; and (3) each
been visited once, Leiden visits only nodes whose neigh-      part is also subpartition γ-dense itself. Subpartition γ-
bourhood has changed, whereas Louvain keeps visiting          density does not imply that individual nodes are locally
all nodes in the network. In this way, Leiden implements      optimally assigned. It only implies that individual nodes
the local moving phase more efficiently than Louvain.         are well connected to their community.
                                                                                                                                6

                                                                  performance of the two algorithms in practice1 . All ex-
TABLE II. Overview of the empirical networks and of the
                                                                  periments were run on a computer with 64 Intel Xeon
maximal modularity after 10 replications of 10 iterations each,
both for the Louvain and for the Leiden algorithm.                E5-4667v3 2GHz CPUs and 1TB internal memory. In all
                                                                  experiments reported here, we used a value of 0.01 for the
                                         Max. modularity          parameter θ that determines the degree of randomness in
                        Nodes Degree Louvain       Leiden         the refinement phase of the Leiden algorithm. However,
  DBLPa             317 080        6.6    0.8262   0.8387
                                                                  values of θ within a range of roughly [0.0005, 0.1] all pro-
  Amazona           334 863        5.6    0.9301   0.9341         vide reasonable results, thus allowing for some, but not
  IMDBb             374 511       80.2    0.7062   0.7069         too much randomness. We use six empirical networks
  Live Journala   3 997 962       17.4    0.7653   0.7739         in our analysis. These are the same networks that were
  Web of Sciencec 9 811 130       21.2    0.7911   0.7951         also studied in an earlier paper introducing the smart lo-
  Web UKd        39 252 879       39.8    0.9796   0.9801         cal move algorithm [15]. Table II provides an overview of
a https://snap.stanford.edu/data/                                 the six networks. First, we show that the Louvain algo-
b https://sparse.tamu.edu/Barabasi/NotreDame_actors               rithm finds disconnected communities, and more gener-
c Data cannot be shared due to license restrictions.              ally, badly connected communities in the empirical net-
d http://law.di.unimi.it/webdata/uk-2005/
                                                                  works. Second, to study the scaling of the Louvain and
                                                                  the Leiden algorithm, we use benchmark networks, al-
                                                                  lowing us to compare the algorithms in terms of both
  In the case of the Louvain algorithm, after a stable it-        computational time and quality of the partitions. Fi-
eration, all subsequent iterations will be stable as well.        nally, we compare the performance of the algorithms on
Hence, no further improvements can be made after a sta-           the empirical networks. We find that the Leiden algo-
ble iteration of the Louvain algorithm. This contrasts            rithm commonly finds partitions of higher quality in less
with the Leiden algorithm. After a stable iteration of            time. The difference in computational time is especially
the Leiden algorithm, the algorithm may still be able to          pronounced for larger networks, with Leiden being up to
make further improvements in later iterations. In fact,           20 times faster than Louvain in empirical networks.
when we keep iterating the Leiden algorithm, it will con-
verge to a partition for which it is guaranteed that:
                                                                            A.    Badly connected communities
   5. All communities are uniformly γ-dense.
                                                                     We study the problem of badly connected communi-
   6. All communities are subset optimal.
                                                                  ties when using the Louvain algorithm for several empir-
                                                                  ical networks. For each community in a partition that
A community is uniformly γ-dense if there are no subsets
                                                                  was uncovered by the Louvain algorithm, we determined
of the community that can be separated from the com-
                                                                  whether it is internally connected or not. In addition,
munity. Uniform γ-density means that no matter how a
                                                                  to analyse whether a community is badly connected, we
community is partitioned into two parts, the two parts
                                                                  ran the Leiden algorithm on the subnetwork consisting of
will always be well connected to each other. Furthermore,
                                                                  all nodes belonging to the community.2 The Leiden al-
if all communities in a partition are uniformly γ-dense,
                                                                  gorithm was run until a stable iteration was obtained.
the quality of the partition is not too far from optimal,
                                                                  When the Leiden algorithm found that a community
as shown in Appendix E. A community is subset optimal
                                                                  could be split into multiple subcommunities, we counted
if all subsets of the community are locally optimally as-
                                                                  the community as badly connected. Note that if Lei-
signed. That is, no subset can be moved to a different
                                                                  den finds subcommunities, splitting up the community is
community. Subset optimality is the strongest guarantee
                                                                  guaranteed to increase modularity. Conversely, if Leiden
that is provided by the Leiden algorithm. It implies uni-
                                                                  does not find subcommunities, there is no guarantee that
form γ-density and all the other above-mentioned prop-
                                                                  modularity cannot be increased by splitting up the com-
erties.
                                                                  munity. Hence, by counting the number of communities
   An overview of the various guarantees is presented in
                                                                  that have been split up, we obtained a lower bound on the
Table I.
                                                                  number of communities that are badly connected. The


         IV.    EXPERIMENTAL ANALYSIS
                                                                  1 We  implemented both algorithms in Java, available from
   In the previous section, we showed that the Leiden              github.com/CWTSLeiden/networkanalysis and deposited at
                                                                   Zenodo [23]. Additionally, we implemented a Python pack-
algorithm guarantees a number of properties of the par-
                                                                   age, available from github.com/vtraag/leidenalg and deposited
titions uncovered at different stages of the algorithm. We         at Zenodo [24].
also suggested that the Leiden algorithm is faster than           2 We ensured that modularity optimisation for the subnetwork

the Louvain algorithm, because of the fast local move              was fully consistent with modularity optimisation for the whole
approach. In this section, we analyse and compare the              network [13].
                                                                                                                                       7


                      Disconnected (Louvain) Badly connected (Louvain)       come disconnected in the second iteration. Indeed, the
                     Badly connected (Leiden)
                                                                             percentage of disconnected communities becomes more
                                                                             comparable to the percentage of badly connected com-
                               DBLP                         Amazon
                                                                             munities in later iterations. Nonetheless, some networks
                30                                                           still show large differences. For example, after four itera-
                25                                                           tions, the Web UK network has 8% disconnected commu-
                20                                                           nities, but twice as many badly connected communities.
                15
                10
                                                                             Even worse, the Amazon network has 5% disconnected




% communities
                 5                                                           communities, but 25% badly connected communities.
                 0                                                              The above results shows that the problem of discon-
                               IMDB                       Live Journal       nected and badly connected communities is quite per-
                5                                                            vasive in practice. Because the percentage of discon-
                0                                                            nected communities in the first iteration of the Louvain
                           Web of Science                Web UK (2005)       algorithm usually seems to be relatively low, the prob-
                25
                20                                                           lem may have escaped attention from users of the algo-
                15                                                           rithm. However, focussing only on disconnected commu-
                10                                                           nities masks the more fundamental issue: Louvain finds
                 5                                                           arbitrarily badly connected communities. The high per-
                 0                                                           centage of badly connected communities attests to this.
                       1      2     3       4       1       2     3      4
                                                                             Besides being pervasive, the problem is also sizeable. In
                                            Iterations                       the worst case, almost a quarter of the communities are
                                                                             badly connected. This may have serious consequences
FIG. 4. Badly connected communities. Percentage of                           for analyses based on the resulting partitions. For exam-
communities found by the Louvain algorithm that are either                   ple, nodes in a community in biological or neurological
disconnected or badly connected compared to percentage of                    networks are often assumed to share similar functions or
badly connected communities found by the Leiden algorithm.
                                                                             behaviour [25]. However, if communities are badly con-
Note that communities found by the Leiden algorithm are
guaranteed to be connected.                                                  nected, this may lead to incorrect attributions of shared
                                                                             functionality. Similarly, in citation networks, such as the
                                                                             Web of Science network, nodes in a community are usu-
count of badly connected communities also included dis-                      ally considered to share a common topic [26, 27]. Again,
connected communities. For each network, we repeated                         if communities are badly connected, this may lead to in-
the experiment 10 times. We used modularity with a                           correct inferences of topics, which will affect bibliomet-
resolution parameter of γ = 1 for the experiments.                           ric analyses relying on the inferred topics. In short, the
                                                                             problem of badly connected communities has important
   As can be seen in Fig. 4, in the first iteration of the
                                                                             practical consequences.
Louvain algorithm, the percentage of badly connected
communities can be quite high. For the Amazon, DBLP                             The Leiden algorithm has been specifically designed
and Web UK networks, Louvain yields on average respec-                       to address the problem of badly connected communities.
tively 23%, 16% and 14% badly connected communities.                         Fig. 4 shows how well it does compared to the Louvain
The percentage of disconnected communities is more lim-                      algorithm. The Leiden algorithm guarantees all commu-
ited, usually around 1%. However, in the case of the Web                     nities to be connected, but it may yield badly connected
of Science network, more than 5% of the communities are                      communities. In terms of the percentage of badly con-
disconnected in the first iteration.                                         nected communities in the first iteration, Leiden performs
                                                                             even worse than Louvain, as can be seen in Fig. 4. Cru-
   Later iterations of the Louvain algorithm only ag-
                                                                             cially, however, the percentage of badly connected com-
gravate the problem of disconnected communities, even
                                                                             munities decreases with each iteration of the Leiden al-
though the quality function (i.e. modularity) increases.
                                                                             gorithm. Starting from the second iteration, Leiden out-
The second iteration of Louvain shows a large increase
                                                                             performed Louvain in terms of the percentage of badly
in the percentage of disconnected communities. In sub-
                                                                             connected communities. In fact, if we keep iterating the
sequent iterations, the percentage of disconnected com-
                                                                             Leiden algorithm, it will converge to a partition with-
munities remains fairly stable. The increase in the per-
                                                                             out any badly connected communities, as discussed in
centage of disconnected communities is relatively limited
                                                                             Section III. Hence, the Leiden algorithm effectively ad-
for the Live Journal and Web of Science networks. Other
                                                                             dresses the problem of badly connected communities.
networks show an almost tenfold increase in the percent-
age of disconnected communities. The percentage of dis-
connected communities even jumps to 16% for the DBLP
network. The percentage of badly connected communi-                                         B.   Benchmark networks
ties is less affected by the number of iterations of the
Louvain algorithm. Presumably, many of the badly con-                          To study the scaling of the Louvain and the Leiden al-
nected communities in the first iteration of Louvain be-                     gorithm, we rely on a variant of a well-known approach
                                                                                                                                                                        8

                                                                                   Louvain          Leiden
                                  µ = 0.2                            µ = 0.4                             µ = 0.6                                    µ = 0.8
                     0.8                             0.6                                    0.4
                                                                                                                                0.26
                   0.78                             0.58
       Quality
                                                                                           0.38
                                                                                                                                0.24
                   0.76                             0.56
                                                                                           0.36                                 0.22
                   0.74                             0.54
                                                                                           0.34

                    103                              103                                                                         105
                                                                                           103

       Time (s)
                    101                              101                                                                         102
                                                                                           101
                   10−1                             10−1                                                                        10−1
                                                                                         10−1

                            103    105        107            103         105       107             103        105         107           103          105         107
                                                                                         Nodes



FIG. 5. Scaling of benchmark results for network size. Speed and quality of the Louvain and the Leiden algorithm
for benchmark networks of increasing size (two iterations). For larger networks and higher values of µ, Louvain is much slower
than Leiden. For higher values of µ, Leiden finds better partitions than Louvain.


                                                                                     Louvain         Leiden
                                   µ = 0.2                               µ = 0.4                             µ = 0.6                                 µ = 0.8
                   0.7974                                                                    0.4                                 0.21
                                                     0.597
                                                                                            0.38

   n = 106
                  0.79735                                                                                                       0.208
                                                                                            0.36                                0.206
                   0.7973                            0.596
                                                                                            0.34                                0.204
                  0.79725                                                                   0.32                                0.202
                                                     0.595

        Quality
                             20 40 60 80 100                       40 60 80 100 120                      100        200   300                        102          103

                  0.80034                           0.6005                                   0.4                                0.208

   n = 107
                  0.80032                              0.6                                  0.38
                                                                                                                                0.206
                   0.8003                                                                   0.36
                  0.80028                           0.5995                                                                      0.204
                                                                                            0.34
                  0.80026                            0.599                                  0.32

                                  500       1,000                  500     1,000   1,500             1,0002,0003,0004,000                     103          104
                                                                                         Time (s)



FIG. 6. Runtime versus quality for benchmark networks. Speed and quality for the first 10 iterations of the Louvain
and the Leiden algorithm for benchmark networks (n = 106 and n = 107 ). The horizontal axis indicates the cumulative time
taken to obtain the quality indicated on the vertical axis. Each point corresponds to a certain iteration of an algorithm, with
results averaged over 10 experiments. In general, Leiden is both faster than Louvain and finds better partitions.


for constructing benchmark networks [28]. We generated                                   probability µ and within a community with a probability
benchmark networks in the following way. First, we cre-                                  1 − µ. We applied the Louvain and the Leiden algorithm
ated a specified number of nodes and we assigned each                                    to exactly the same networks, using the same seed for
node to a community. Communities were all of equal                                       the random number generator. For both algorithms, 10
size. A community size of 50 nodes was used for the re-                                  iterations were performed. We used the CPM quality
sults presented below, but larger community sizes yielded                                function. The value of the resolution parameter was de-
qualitatively similar results. We then created a certain                                 termined based on the so-called mixing parameter µ [13].
number of edges such that a specified average degree hki                                 We generated networks with n = 103 to n = 107 nodes.
was obtained. For the results reported below, the average                                For each set of parameters, we repeated the experiment
degree was set to hki = 10. Edges were created in such                                   10 times. Below, the quality of a partition is reported as
                                                                                          H
a way that an edge fell between two communities with a                                   2m , where H is defined in Eq. (2) and m is the number
                                                                                                                                    9

                                                        Louvain          10,000
                                                                                         Louvain
           105
                                                                                          Leiden
                                                                               1,000
             4
           10

Time (s)
                                                                    Time (s)
                                                                                100
             3
           10
                                                        Leiden
                                                                                 10
           102
                 0.2      0.4        0.6        0.8
                                µ                                                 1


                                                                                                     IM
                                                                                                               l
                                                                                       BLP    azon            rn a
                                                                                                                        ce   00
                                                                                                                               )
FIG. 7. Scaling of benchmark results for difficulty of
                                                                                  D                    DB   Jo
                                                                                                                     ien        5
the partition. Speed of the first iteration of the Louvain                               Am                    u     Sc      (2
and the Leiden algorithm for benchmark networks with in-                                               Live        of     UK
creasingly difficult partitions (n = 107 ). In the most difficult
                                                                                                             Web     Web
case (µ = 0.9), Louvain requires almost 2.5 days, while Leiden
needs fewer than 10 minutes.
                                                                    FIG. 8.    First iteration runtime for empirical net-
                                                                    works. Speed of the first iteration of the Louvain and the
of edges.                                                           Leiden algorithm for six empirical networks. Leiden is faster
                                                                    than Louvain especially for larger networks.
   As shown in Fig. 5, for lower values of µ the partition
is well defined, and neither the Louvain nor the Leiden
algorithm has a problem in determining the correct par-                                      C.   Empirical networks
tition in only two iterations. Hence, for lower values of
µ, the difference in quality is negligible. However, as µ
increases, the Leiden algorithm starts to outperform the               Analyses based on benchmark networks have only a
Louvain algorithm. The differences are not very large,              limited value because these networks are not represen-
which is probably because both algorithms find parti-               tative of empirical real-world networks. In particular,
tions for which the quality is close to optimal, related to         benchmark networks have a rather simple structure. Em-
the issue of the degeneracy of quality functions [29].              pirical networks show a much richer and more complex
                                                                    structure. We now compare how the Leiden and the Lou-
   The Leiden algorithm is clearly faster than the Louvain          vain algorithm perform for the six empirical networks
algorithm. For lower values of µ, the correct partition             listed in Table II. Our analysis is based on modularity
is easy to find and Leiden is only about twice as fast as           with resolution parameter γ = 1. For each network, Ta-
Louvain. However, for higher values of µ, Leiden becomes            ble II reports the maximal modularity obtained using the
orders of magnitude faster than Louvain, reaching 10–100            Louvain and the Leiden algorithm.
times faster runtimes for the largest networks. As can be              As can be seen in Fig. 8, the Leiden algorithm is signifi-
seen in Fig. 7, whereas Louvain becomes much slower for             cantly faster than the Louvain algorithm also in empirical
more difficult partitions, Leiden is much less affected by          networks. In the first iteration, Leiden is roughly 2–20
the difficulty of the partition.                                    times faster than Louvain. The speed difference is espe-
  Fig. 6 presents total runtime versus quality for all iter-        cially large for larger networks. This is similar to what
ations of the Louvain and the Leiden algorithm. As can              we have seen for benchmark networks. For the Ama-
be seen in the figure, Louvain quickly reaches a state in           zon and IMDB networks, the first iteration of the Leiden
which it is unable to find better partitions. On the other          algorithm is only about 1.6 times faster than the first
hand, Leiden keeps finding better partitions, especially            iteration of the Louvain algorithm. However, Leiden is
for higher values of µ, for which it is more difficult to           more than 7 times faster for the Live Journal network,
identify good partitions. A number of iterations of the             more than 11 times faster for the Web of Science network
Leiden algorithm can be performed before the Louvain                and more than 20 times faster for the Web UK network.
algorithm has finished its first iteration. Later iterations        In fact, for the Web of Science and Web UK networks,
of the Louvain algorithm are very fast, but this is only            Fig. 9 shows that more than 10 iterations of the Leiden
because the partition remains the same. With one ex-                algorithm can be performed before the Louvain algorithm
ception (µ = 0.2 and n = 107 ), all results in Fig. 6 show          has finished its first iteration.
that Leiden outperforms Louvain in terms of both com-                  As shown in Fig. 9, the Leiden algorithm also performs
putational time and quality of the partitions.                      better than the Louvain algorithm in terms of the qual-
                                                                                                                           10

ity of the partitions that are obtained. For all networks,      while subsequent iterations require about 40 seconds.
Leiden identifies substantially better partitions than Lou-
vain. Louvain quickly converges to a partition and is then
unable to make further improvements. In contrast, Lei-                             V.    DISCUSSION
den keeps finding better partitions in each iteration.
                                                                   Community detection is an important task in the anal-
                                                                ysis of complex networks. Finding communities in large
   The quality improvement realised by the Leiden algo-         networks is far from trivial: algorithms need to be fast,
rithm relative to the Louvain algorithm is larger for em-       but they also need to provide high-quality results. One
pirical networks than for benchmark networks. Hence,            of the most widely used algorithms is the Louvain algo-
the complex structure of empirical networks creates an          rithm [10], which is reported to be among the fastest and
even stronger need for the use of the Leiden algorithm.         best performing community detection algorithms [11, 12].
Leiden keeps finding better partitions for empirical net-       However, as shown in this paper, the Louvain algorithm
works also after the first 10 iterations of the algorithm.      has a major shortcoming: the algorithm yields commu-
This contrasts to benchmark networks, for which Leiden          nities that may be arbitrarily badly connected. Commu-
often converges after a few iterations. For empirical net-      nities may even be disconnected.
works, it may take quite some time before the Leiden               To overcome the problem of arbitrarily badly con-
algorithm reaches its first stable iteration. As can be         nected communities, we introduced a new algorithm,
seen in Fig. 10, for the IMDB and Amazon networks,              which we refer to as the Leiden algorithm. This algo-
Leiden reaches a stable iteration relatively quickly, pre-      rithm provides a number of explicit guarantees. In par-
sumably because these networks have a fairly simple com-        ticular, it yields communities that are guaranteed to be
munity structure. The DBLP network is somewhat more             connected. Moreover, when the algorithm is applied it-
challenging, requiring almost 80 iterations on average to       eratively, it converges to a partition in which all subsets
reach a stable iteration. The Web of Science network is         of all communities are guaranteed to be locally optimally
the most difficult one. For this network, Leiden requires       assigned. In practical applications, the Leiden algorithm
over 750 iterations on average to reach a stable iteration.     convincingly outperforms the Louvain algorithm, both in
Importantly, the first iteration of the Leiden algorithm is     terms of speed and in terms of quality of the results, as
the most computationally intensive one, and subsequent          shown by the experimental analysis presented in this pa-
iterations are faster. For example, for the Web of Science      per. We conclude that the Leiden algorithm is strongly
network, the first iteration takes about 110–120 seconds,       preferable to the Louvain algorithm.




 [1] S. Fortunato, Phys. Rep. 486, 75 (2010).                   [15] L. Waltman and N. J. van Eck, Eur. Phys. J. B 86, 471
 [2] M. A. Porter, J.-P. Onnela, and P. J. Mucha, Not. AMS           (2013).
     56, 1082 (2009).                                           [16] N. Ozaki, H. Tezuka, and M. Inaba, Int. J. Comput.
 [3] M. E. J. Newman and M. Girvan, Phys. Rev. E 69,                 Electr. Eng. 8, 207 (2016).
     026113 (2004).                                             [17] S. Bae, D. Halperin, J. D. West, M. Rosvall, and
 [4] J. Reichardt and S. Bornholdt, Phys. Rev. E 74, 016110          B. Howe, ACM Trans. Knowl. Discov. Data 11, 1 (2017).
     (2006).                                                    [18] V. A. Traag, Phys. Rev. E 92, 032801 (2015).
 [5] U. Brandes, D. Delling, M. Gaertler, R. Gorke, M. Hoe-     [19] U. Raghavan, R. Albert, and S. Kumara, Phys. Rev. E
     fer, Z. Nikoloski, D. Wagner, R. G, M. Hoefer,                  76, 036106 (2007).
     Z. Nikoloski, and D. Wagner, IEEE Trans. Knowl. Data       [20] M. D. Luecken, Application of multi-resolution partition-
     Eng. 20, 172 (2008).                                            ing of interaction networks to the study of complex dis-
 [6] A. Clauset, M. E. J. Newman, and C. Moore, Phys. Rev.           ease, Ph.D. thesis, University of Oxford (2016).
     E 70, 066111 (2004).                                       [21] F. A. Wolf, F. Hamey, M. Plass, J. Solana, J. S. Dahlin,
 [7] J. Duch and A. Arenas, Phys. Rev. E 72, 027104 (2005).          B. Gottgens, N. Rajewsky, L. Simon, and F. J. Theis,
 [8] R. Guimerà and L. A. Nunes Amaral, Nature 433, 895              bioRxiv (2018), 10.1101/208819.
     (2005).                                                    [22] R. Rotta and A. Noack, J. Exp. Algorithmics 16, 2.1
 [9] M. E. J. Newman, Phys. Rev. E 74, 036104 (2006).                (2011).
[10] V. D. Blondel, J.-L. Guillaume, R. Lambiotte, and          [23] V. A. Traag, L. Waltman, and N. J. van Eck, “net-
     E. Lefebvre, J. Stat. Mech. Theory Exp. 10008, 6 (2008).        workanalysis,” Zenodo, 10.5281/zenodo.1466831 (2018),
[11] A. Lancichinetti and S. Fortunato, Phys. Rev. E 80,             Source Code.
     056117 (2009).                                             [24] V. A. Traag, “leidenalg 0.7.0,” Zenodo, 10.5281/zen-
[12] Z. Yang, R. Algesheimer, and C. J. Tessone, Sci. Rep.           odo.1469357 (2018), Source Code.
     6, 30750 (2016).                                           [25] E. Bullmore and O. Sporns, Nat. Rev. Neurosci. 10, 186
[13] V. A. Traag, P. Van Dooren, and Y. Nesterov, Phys.              (2009).
     Rev. E 84, 016114 (2011).                                  [26] L. Waltman and N. J. van Eck, J. Am. Soc. Inf. Sci.
[14] S. Fortunato and M. Barthélemy, Proc. Natl. Acad. Sci.          Technol. 63, 2378 (2012).
     U. S. A. 104, 36 (2007).                                   [27] R. Klavans and K. W. Boyack, J. Assoc. Inf. Sci. Technol.
                                                                                                                                                                11

                                        Louvain       Leiden                                                  1,000
                            DBLP                            Amazon




                                                                             No. iterations until stability
                                              0.934
          0.835                               0.932
                                                                                                               300
Quality
           0.83                                0.93
                                              0.928
          0.825
                                              0.926

                  1         2      3     4            1     2     3      4                                     100
                            IMDB                          Live Journal

          0.704                                0.77


Quality
          0.702
                                               0.76                                                             30
            0.7
          0.698
                                               0.75                                                                   P         n    B      nal   ien      5)
                                                                                                                      BL    az o    D                ce   00
                                                                                                                 D                  IM   Jour
                      10        20                        100     200                                                      Am                   Sc        (2
                      Web of Science                        Web UK                                                                   Live    of      UK
                                                                                                                                          Web     W
                                               0.98
                                                                                                                                                   eb
           0.79


Quality
          0.785                              0.9798

           0.78                              0.9796
                                                                               FIG. 10. Number of iterations until stability. Number
          0.775                              0.9794                            of iterations before the Leiden algorithm has reached a stable
                                                                               iteration for six empirical networks. In a stable iteration, the
                      1,000     2,000                     2,000    4,000       partition is guaranteed to be node optimal and subpartition
                           Time (s)                        Time (s)            γ-dense.


                                                                                                              AUTHOR CONTRIBUTIONS STATEMENT
FIG. 9.    Runtime versus quality for empirical net-
works. Speed and quality for the first 10 iterations of the
Louvain and the Leiden algorithm for six empirical networks.                   All authors conceived the algorithm and contributed to
The horizontal axis indicates the cumulative time taken to                     the source code. VAT performed the experimental analy-
obtain the quality indicated on the vertical axis. Each point                  sis. VAT and LW wrote the manuscript. NJvE reviewed
corresponds to a certain iteration of an algorithm, with re-                   the manuscript.
sults averaged over 10 experiments. Leiden is both faster
than Louvain and finds better partitions.
                                                                                                                      ADDITIONAL INFORMATION


     68, 984 (2017).                                                           Competing interests
[28] A. Lancichinetti, S. Fortunato, and F. Radicchi, Phys.                    The authors act as bibliometric consultants to CWTS
     Rev. E 78, 046110 (2008).                                                 B.V., which makes use of community detection algo-
[29] B. H. Good, Y. A. De Montjoye, and A. Clauset, Phys.                      rithms in commercial products and services.
     Rev. E 81, 046106 (2010).
[30] V. A. Traag and J. Bruggeman, Phys. Rev. E 80, 036115
     (2009).
[31] T. N. Dinh, X. Li, and M. T. Thai, in 2015 IEEE Int.
     Conf. Data Min. (IEEE, 2015) pp. 101–110.




                      ACKNOWLEDGMENTS


We gratefully acknowledge computational facilities pro-
vided by the LIACS Data Science Lab Computing Facili-
ties through Frank Takes. We thank Lovro S̆ubelj for his
comments on an earlier version of this paper.
                                                                                                                       12

                               Appendix A: Pseudo-code and mathematical notation

   Pseudo-code for the Louvain algorithm and the Leiden algorithm is provided in Algorithms A.1 and A.2, respectively.
Below we discuss the mathematical notation that is used in the pseudo-code and also in the mathematical results
presented in Appendices C, D, and E. There are some uncommon elements in the notation. In particular, the idea of
sets of sets plays an important role, and some concepts related to this idea need to be introduced.
   Let G = (V, E) be a graph with n = |V | nodes and m = |E| edges. Graphs are assumed to be undirected. With the
exception of Theorem 14 in Appendix E, the mathematical results presented in this paper apply to both unweighted
and weighted graphs. For simplicity, our mathematical notation assumes graphs to be unweighted, although the
notation does allow for multigraphs. A partition P = {C1 S     , . . . , Cr } consists of r = |P | communities, where each
community Ci ⊆ V consists of a set of nodes such that V = i Ci and Ci ∩ Cj = ∅ for all i 6= j. For two sets R and
S, we sometimes use R + S to denote the union R ∪ S and R − S to denote the difference R \ S.
   A quality function H(G, P ) assigns a “quality” to a partition P of a graph G. We aim to find a partition with the
highest possible quality. The graph G is often clear from the context, and we therefore usually write H(P ) instead
of H(G, P ). Based on partition P , graph G can be aggregated into a new graph G0 . Graph G is then called the base
graph, while graph G0 is called the aggregate graph. The nodes of the aggregate graph G0 are the communities in the
partition P of the base graph G, i.e. V (G0 ) = P . The edges of the aggregate graph G0 are multi-edges. The number of
edges between two nodes in the aggregate graph G0 equals the number of edges between nodes in the two corresponding
communities in the base graph G. Hence, E(G0 ) = {(C, D) | (u, v) ∈ E(G), u ∈ C ∈ P , v ∈ D ∈ P }, where E(G0 )
is a multiset. A quality function must have the property that H(G, P ) = H(G0 , P 0 ), where P 0 = {{v} | v ∈ V (G0 )}
denotes the singleton partition of the aggregate graph G0 . This ensures that a quality function gives consistent results
for base graphs and aggregate graphs.
   We denote by P (v 7→ C) the partition that is obtained when we start from partition P and we then move node
v to community C. We write ∆HP (v 7→ C) for the change in the quality function by moving node v to community
C for some partition P . In other words, ∆HP (v 7→ C) = H(P (v 7→ C)) − H(P ). We usually leave the partition P
implicit and simply write ∆H(v 7→ C). Similarly, we denote by ∆HP (S 7→ C) the change in the quality function by
moving a set of nodes S to community C. An empty community is denoted by ∅. Hence, ∆HP (S 7→ ∅) is the change
in the quality function by moving a set of nodes S to an empty (i.e. new) community.
   Now consider a community C that consists of two parts S1 and S2 such that C = S1 ∪ S2 and S1 ∩ S2 = ∅. Suppose
that S1 and S2 are disconnected. In other words, there are no edges between nodes in S1 and S2 . We then require a
quality function to have the property that ∆H(S1 7→ ∅) > 0 and ∆H(S2 7→ ∅) > 0. This guarantees that a partition
can always be improved by splitting a community into its connected components. This comes naturally for most
definitions of a community, but this is not the case when considering for example negative links [30].
   Because nodes in an aggregate graph are sets themselves, it is convenient to define some recursive properties.
Definition 1. The recursive size of a set S is defined as
                                                               X
                                                       kSk =         ksk,                                            (A1)
                                                               s∈S

where ksk = 1 if s is not a set itself. The flattening operation for a set S is defined as
                                                             [
                                                   flat(S) =    flat(s),                                             (A2)
                                                               s∈S

where flat(s) = s if s is not a set itself. A set that has been flattened is called a flat set.
  The recursive size of a set corresponds to the usual definition of set size in case the elements of a set are not
sets themselves, but it generalizes this definition whenever the elements are sets themselves. For example, if S =
{{a, b}, {c}, {d, e, f }}, then
                                      kSk = k{a, b}k + k{c}k + k{d, e, f }k
                                          = (kak + kbk) + kck + (kdk + kek + kf k)
                                          = 2 + 1 + 3 = 6.
This contrasts with the traditional size of a set, which is |S| = 3, because S contains 3 elements. The fact that the
elements are sets themselves plays no role in the traditional size of a set. The flattening of S is
                                     flat(S) = flat({a, b}) ∪ flat({c}) ∪ flat({d, e, f })
                                             =a∪b∪c∪d∪e∪f
                                             = {a, b, c, d, e, f }.
                                                                                                                         13

Note that kSk = | flat(S)|.
Definition 2. The flattening operation for a partition P is defined as

                                              flat∗ (P ) = {flat(C) | C ∈ P }.                                         (A3)

Hence, flat∗ (P ) denotes the operation in which each community C ∈ P is flattened. A partition that has been
flattened is called a flat partition.
  For any partition of an aggregate graph, the equivalent partition of the base graph can be obtained by applying
the flattening operation.
  Additionally, we need some terminology to describe the connectivity of communities.
Definition 3. Let G = (V, E) be a graph, and let P be a partition of G. Furthermore, let H(C) be the subgraph
induced by a community C ∈ P , i.e. V (H) = C and E(H) = {(u, v) | (u, v) ∈ E(G), u, v ∈ C}. A community C ∈ P
is called connected if H(C) is a connected graph. Conversely, a community C ∈ P is called disconnected if H(C) is a
disconnected graph.
  The mathematical proofs presented in this paper rely on the Constant Potts Model (CPM) [13]. This quality
function has important advantages over modularity. In particular, unlike modularity, CPM does not suffer from the
problem of the resolution limit [13, 14]. Moreover, our mathematical definitions and proofs are quite elegant when
expressed in terms of CPM. The CPM quality function is defined as
                                                  X               
                                                                     kCk
                                                                         
                                       H(G, P ) =      E(C, C) − γ          ,                                 (A4)
                                                                      2
                                                     C∈P

where E(C, D) = |{(u, v) ∈ E(G) | u ∈ C, v ∈ D}| denotes the number of edges between nodes in communities C and
D. Note that this definition can also be used for aggregate graphs because E(G) is a multiset.
   The mathematical results presented in this paper also extend to modularity, although the formulations are less
elegant. Results for modularity are straightforward to prove by redefining the recursive size kSk of a set S. We need
to define the size of a node v in the base graph as kvk = kv instead of kvk = 1, where kv is the degree of node v.
Furthermore, we need to rescale the resolution parameter γ by 2m. Modularity can then be written as
                                                  X                       
                                                                   γ kCk
                                      H(G, P ) =       E(C, C) −               .                                 (A5)
                                                                  2m 2
                                                    C∈P

                                                                   1                         γ P kCk  γ
Note that, in addition to the overall multiplicative factor of 2m    , this adds a constant 2m  C 2 = 2 to the ordinary
definition of modularity [3]. However, this does not matter for optimisation or for the proofs.
   As discussed in the main text, the Louvain and the Leiden algorithm can be iterated by performing multiple
consecutive iterations of the algorithm, using the partition identified in one iteration as starting point for the next
iteration. In this way, a sequence of partitions P0 , P1 , . . . is obtained such that Pt+1 = Louvain(G, Pt ) or Pt+1 =
Leiden(G, Pt ). The initial partition P0 usually is the singleton partition of the graph G, i.e. P0 = {{v} | v ∈ V }.


                        Appendix B: Disconnected communities in the Louvain algorithm

   In this appendix, we analyse the problem that communities obtained using the Louvain algorithm may be discon-
nected. This problem is also discussed in the main text (Section II A), using the example presented in Fig. 2. However,
the main text offers no numerical details. These details are provided below.
   We consider the CPM quality function with a resolution of γ = 17 . In the example presented in Fig. 2, the edges
between nodes 0 and 1 and between nodes 0 and 4 have a weight of 2, as indicated by the thick lines in the figure.
All other edges have a weight of 1. The Louvain algorithm starts from a singleton partition, with each node being
assigned to its own community. The algorithm then keeps iterating over all nodes, moving each node to its optimal
community. Depending on the order in which the nodes are visited, the following could happen. Node 1 is visited
first, followed by node 4. Nodes 1 and 4 join the community of node 0, because the weight of the edges between nodes
0 and 1 and between nodes 0 and 4 is sufficiently high. For node 1, the best move clearly is to join the community of
node 0. For node 4, the benefit of joining the community of nodes 0 and 1 then is 2 − γ · 2 = 12 7 . This is larger than the
benefit of joining the community of node 5 or 6, which is 1 − γ · 1 = 67 . Next, nodes 2, 3, 5 and 6 are visited. For these
nodes, it is beneficial to join the community of nodes 0, 1 and 4, because joining this community has a benefit of at
                                                                                                                        14

 1: function Louvain(Graph G, Partition P )
 2:    do
 3:       P ← MoveNodes(G, P )                                                        . Move nodes between communities
 4:       done ← |P | = |V (G)|                                . Terminate when each community consists of only one node
 5:       if not done then
 6:           G ← AggregateGraph(G, P )                                      . Create aggregate graph based on partition P
 7:           P ← SingletonPartition(G)                        . Assign each node in aggregate graph to its own community
 8:       end if
 9:    while not done
10:    return flat∗ (P )
11: end function

12: function MoveNodes(Graph G, Partition P )
13:    do
14:       Hold = H(P )
15:       for v ∈ V (G) do                                                                 . Visit nodes (in random order)
16:          C 0 ← arg maxC∈P ∪∅ ∆HP (v 7→ C)                                      . Determine best community for node v
17:          if ∆HP (v 7→ C 0 ) > 0 then                                  . Perform only strictly positive node movements
18:              v 7→ C 0                                                                 . Move node v to community C 0
19:          end if
20:       end for
21:    while H(P ) > Hold                                                    . Continue until no more nodes can be moved
22:    return P
23: end function

24: function AggregateGraph(Graph G, Partition P )
25:    V ←P                                                                . Communities become nodes in aggregate graph
26:    E ← {(C, D) | (u, v) ∈ E(G), u ∈ C ∈ P , v ∈ D ∈ P }                                             . E is a multiset
27:    return Graph(V, E)
28: end function

29: function SingletonPartition(Graph G)
30:    return {{v} | v ∈ V (G)}                                                   . Assign each node to its own community
31: end function

                                         ALGORITHM A.1. Louvain algorithm.


least 1 − γ · 6 = 17 > 0. This then yields the situation portrayed in Fig. 2(a). After some node movements in the rest
of the graph, some neighbours of node 0 in the rest of the graph end up together in a new community. Consequently,
when node 0 is visited, it can best be moved to this new community, which gives the situation depicted in Fig. 2(b).
In particular, suppose there are 5 nodes in the new community, all of which are connected to node 0. In that case, the
benefit for node 0 of moving to this community is 5 − γ · 5 = 307 , while the benefit of staying in the current community
is only 2 · 2 − γ · 6 = 22
                         7 . After node 0 has moved, nodes 1 and   4 are still locally optimally assigned. For these nodes,
the benefit of moving to the new community of node 0 is 2 − γ · 6 = 87 . This is smaller than the benefit of staying
in the current community, which is 2 − γ · 5 = 79 . Finally, nodes 2, 3, 5 and 6 are all locally optimally assigned, as
1 − γ · 5 = 27 > 0. Hence, we end up with a community that is disconnected. In later stages of the Louvain algorithm,
there will be no possibility to repair this.
   The example presented above considers a weighted graph, but this graph can be assumed to be an aggregate graph
of an unweighted base graph, thus extending the example also to unweighted graphs. Although the example uses
the CPM quality function, similar examples can be given for modularity. However, because of the dependency of
modularity on the number of edges m, the calculations for modularity are a bit more complex. Importantly, both for
CPM and for modularity, the Louvain algorithm suffers from the problem of disconnected communities.


                                   Appendix C: Reachability of optimal partitions

  In this appendix, we consider two types of move sequences: non-decreasing move sequences and greedy move
sequences. For each type of move sequence, we study whether all optimal partitions are reachable. We first show that
this is not the case for greedy move sequences. In particular, we show that for some optimal partitions there does not
exist a greedy move sequence that is able to reach the partition. We then show that optimal partitions can always
                                                                                                                           15

 1: function Leiden(Graph G, Partition P )
 2:    do
 3:       P ← MoveNodesFast(G, P )                                                     . Move nodes between communities
 4:       done ← |P | = |V (G)|                                 . Terminate when each community consists of only one node
 5:       if not done then
 6:           Prefined ← RefinePartition(G, P )                                                          . Refine partition P
 7:           G ← AggregateGraph(G, Prefined )                    . Create aggregate graph based on refined partition Prefined
 8:           P ← {{v | v ⊆ C, v ∈ V (G)} | C ∈ P }                                              . But maintain partition P
 9:       end if
10:    while not done
11:    return flat∗ (P )
12: end function

13: function MoveNodesFast(Graph G, Partition P )
14:    Q ← Queue(V (G))                                           . Make sure that all nodes will be visited (in random order)
15:    do
16:       v ← Q.remove()                                                                       . Determine next node to visit
17:       C 0 ← arg maxC∈P ∪∅ ∆HP (v 7→ C)                                            . Determine best community for node v
18:       if ∆HP (v 7→ C 0 ) > 0 then                                        . Perform only strictly positive node movements
19:           v 7→ C 0                                                                       . Move node v to community C 0
20:                                     / C0}
              N ← {u | (u, v) ∈ E(G), u ∈                       . Identify neighbours of node v that are not in community C 0
21:           Q.add(N − Q)                                                  . Make sure that these neighbours will be visited
22:       end if
23:    while Q 6= ∅                                                          . Continue until there are no more nodes to visit
24:    return P
25: end function

26: function RefinePartition(Graph G, Partition P )
27:    Prefined ← SingletonPartition(G)                                             . Assign each node to its own community
28:    for C ∈ P do                                                                                      . Visit communities
29:        Prefined ← MergeNodesSubset(G, Prefined , C)                                               . Refine community C
30:    end for
31:    return Prefined
32: end function

33: function MergeNodesSubset(Graph G, Partition P , Subset S)
34:    R = {v | v ∈ S, E(v, S − v) ≥ γkvk · (kSk − kvk)}    . Consider only nodes that are well connected within subset S
35:    for v ∈ R do                                                                        . Visit nodes (in random order)
36:       if v in singleton community then                           . Consider only nodes that have not yet been merged
37:           T ← {C | C ∈ P , C ⊆ S, E(C, S − C) ≥ γkCk · (kSk − kCk)}
                                                                           . Consider only well-connected communities
                                      1
                                exp     ∆HP (v 7→ C)   if ∆HP (v 7→ C) ≥ 0
38:                0
             Pr(C = C) ∼              θ                                      for C ∈ T      . Choose random community C 0
                                0                      otherwise
39:          v 7→ C 0                                                                        . Move node v to community C 0
40:       end if
41:    end for
42:    return P
43: end function

44: function AggregateGraph(Graph G, Partition P )
45:    V ←P                                                                  . Communities become nodes in aggregate graph
46:    E ← {(C, D) | (u, v) ∈ E(G), u ∈ C ∈ P , v ∈ D ∈ P }                                               . E is a multiset
47:    return Graph(V, E)
48: end function

49: function SingletonPartition(Graph G)
50:    return {{v} | v ∈ V (G)}                                                     . Assign each node to its own community
51: end function

                                            ALGORITHM A.2. Leiden algorithm.
                                                                                                                          16

be reached using a non-decreasing move sequence. This result forms the basis for the asymptotic guarantees of the
Leiden algorithm, which are discussed in Appendix D 3.
  We first define the different types of move sequences.
Definition 4. Let G = (V, E) be a graph, and let P0 , . . . , Pτ be partitions of G. A sequence of partitions P0 , . . . , Pτ
is called a move sequence if for each t = 0, . . . , τ − 1 there exists a node vt ∈ V and a community Ct ∈ Pt ∪ ∅ such
that Pt+1 = Pt (vt 7→ Ct ). A move sequence is called non-decreasing if H(Pt+1 ) ≥ H(Pt ) for all t = 0, . . . , τ − 1. A
move sequence is called greedy if H(Pt+1 ) = maxC H(Pt (vt 7→ C)) for all t = 0, . . . , τ − 1.
   In other words, the next partition in a move sequence is obtained by moving a single node to a different community.
Clearly, a greedy move sequence must be non-decreasing, but a non-decreasing move sequence does not need to be
greedy. A natural question is whether for any optimal partition P ∗ there exists a move sequence that starts from the
singleton partition and that reaches the optimal partition, i.e., a move sequence P0 , . . . , Pτ with P0 = {{v} | v ∈ V }
and Pτ = P ∗ . Trivially, it is always possible to reach the optimal partition if we allow all moves—even moves that
decrease the quality function—as is done for example in simulated annealing [4, 8]. However, it can be shown that
there is no need to consider all moves in order to reach the optimal partition. It is sufficient to consider only non-
decreasing moves. On the other hand, considering only greedy moves turns out to be too restrictive to guarantee that
the optimal partition can be reached.


                                          1.   Non-decreasing move sequences

  We here prove that for any graph there exists a non-decreasing move sequence that reaches the optimal partition
P ∗ . The optimal partition can be reached in n − |P ∗ | steps.
Theorem 1. Let G = (V, E) be a graph, and let P ∗ be an optimal partition of G. There then exists a non-decreasing
move sequence P0 , . . . , Pτ with P0 = {{v} | v ∈ V }, Pτ = P ∗ , and τ = n − |P ∗ |.
Proof. Let C ∗ ∈ P ∗ be a community in the optimal partition P ∗ , let v0 ∈ C ∗ be a node in this community, and
let C0 = {v0 }. Let P0 = {{v} | v ∈ V } be the singleton partition. For t = 1, . . . , |C ∗ | − 1, let vt ∈ C ∗ − Ct−1 ,
let Ct = {v0 , . . . , vt } ∈ Pt , and let Pt = Pt−1 (vt 7→ Ct−1 ). We prove by contradiction that there always exists a
non-decreasing move sequence P0 , . . . , P|C ∗ |−1 . Assume that for some t there does not exist a node vt for which
∆H(vt 7→ Ct−1 ) ≥ 0. Let S = C ∗ − Ct−1 and R = Ct−1 . For all v ∈ S,

                                                    E(v, R) − γkvk · kRk < 0.

This implies that
                                                         X
                                          E(S, R) =            E(v, R) < γkSk · kRk.
                                                         v∈S

However, by optimality, for all S ⊆ C ∗ and R = C ∗ − S,

                                                     E(S, R) ≥ γkSk · kRk.

We therefore have a contradiction. Hence, there always exists a non-decreasing move sequence P0 , . . . , P|C ∗ |−1 . This
move sequence reaches the community Ct = C ∗ . The above reasoning can be applied to each community C ∗ ∈ P ∗ .
Consequently, each of these communities can be reached using a non-decreasing   P move sequence. In addition, for each
community C ∗ ∈ P ∗ , this can be done in |C ∗ | − 1 steps, so that in total τ = C ∗ ∈P ∗ (|C ∗ | − 1) = n − |P ∗ | steps are
needed.                                                                                                                    


                                               2.     Greedy move sequences

   We here show that there does not always exist a greedy move sequence that reaches the optimal partition of a
graph. To show this, we provide a counterexample in which we have a graph for which there is no greedy move
sequence that reaches the optimal partition. Our counterexample includes two nodes that should be assigned to
different communities. However, because there is a strong connection between the nodes, in a greedy move sequence
the nodes are always assigned to the same community. We use the CPM quality function in our counterexample, but
a similar counterexample can be given for modularity. The counterexample is illustrated in Fig. C.1. The thick edges
                                                                                                                         17

                                  a)
                                       3                                                7



                                                  2         0      1         5



                                       4                                                6




                                  b)
                                       3                                                7



                                                  2         0      1         5



                                       4                                                6




FIG. C.1. Unreachable optimal partition. A greedy move sequence always reaches the partition in (a), whereas the
partition in (b) is optimal. This demonstrates that for some graphs there does not exist a greedy move sequence that reaches
the optimal partition.


have a weight of 3, while the thin ones have a weight of 32 . The resolution is set to γ = 1. In this situation, nodes 0
and 1 are always joined together in a community. This has a benefit of 3 − γ = 2, which is larger than the benefit of
3 · 23 − γ · 3 = 32 obtained by node 0 joining the community of nodes 2, 3 and 4 or node 1 joining the community of
nodes 5, 6 and 7. Hence, regardless of the exact node order, the partition reached by a greedy move sequence always
consists of three communities. This gives a total quality of
                                                                     
                                                     3·2            2·1
                                        2· 3·3−γ          + 3−γ            = 14,
                                                      2              2

while the optimal partition has only two communities, consisting of nodes {0, 2, 3, 4} and {1, 5, 6, 7} and resulting in
a total quality of
                                                                 
                                                       3      4·3
                                          2· 3·3+3· −γ              = 15.
                                                       2       2

Hence, a greedy move sequence always reaches the partition in Fig. C.1(a), whereas the partition in Fig. C.1(b) is
optimal.


                                  Appendix D: Guarantees of the Leiden algorithm

  In this appendix, we discuss the guarantees provided by the Leiden algorithm. The guarantees of the Leiden
algorithm partly rely on the randomness in the algorithm. We therefore require that θ > 0. Before stating the
guarantees of the Leiden algorithm, we first define a number of properties. We start by introducing some relatively
weak properties, and we then move on to stronger properties. In the following definitions, P is a flat partition of a
graph G = (V, E).
Definition 5 (γ-separation). We call a pair of communities C, D ∈ P γ-separated if ∆H(C 7→ D) = ∆H(D 7→ C) ≤ 0.
A community C ∈ P is γ-separated if C is γ-separated with respect to all D ∈ P . A partition P is γ-separated if all
C ∈ P are γ-separated.
Definition 6 (γ-connectivity). We call a set of nodes S ⊆ C ∈ P γ-connected if |S| = 1 or if S can be partitioned into
two sets R and T such that E(R, T ) ≥ γkRk · kT k and R and T are γ-connected. A community C ∈ P is γ-connected
if S = C is γ-connected. A partition P is γ-connected if all C ∈ P are γ-connected.
Definition 7 (Subpartition γ-density). We call a set of nodes S ⊆ C ∈ P subpartition γ-dense if the following two
conditions are satisfied: (i) ∆H(S 7→ ∅) ≤ 0 and (ii) |S| = 1 or S can be partitioned into two sets R and T such that
                                                                                                                       18

E(R, T ) ≥ γkRk · kT k and R and T are subpartition γ-dense. A community C ∈ P is subpartition γ-dense if S = C
is subpartition γ-dense. A partition P is subpartition γ-dense if all C ∈ P are subpartition γ-dense.
Definition 8 (Node optimality). We call a community C ∈ P node optimal if ∆H(v 7→ D) ≤ 0 for all v ∈ C and all
D ∈ P (or D = ∅). A partition P is node optimal if all C ∈ P are node optimal.
Definition 9 (Uniform γ-density). We call a community C ∈ P uniformly γ-dense if ∆H(S 7→ ∅) ≤ 0 for all S ⊆ C.
A partition P is uniformly γ-dense if all C ∈ P are uniformly γ-dense.
Definition 10 (Subset optimality). We call a community C ∈ P subset optimal if ∆H(S 7→ D) ≤ 0 for all S ⊆ C
and all D ∈ P (or D = ∅). A partition P is subset optimal if all C ∈ P are subset optimal.
   Subset optimality clearly is the strongest property and subsumes all other properties. Uniform γ-density is subsumed
by subset optimality but may be somewhat more intuitive to grasp. It states that any subset of nodes in a community
is always connected to the rest of the community with a density of at least γ. In other words, for all S ⊆ C ∈ P we
have

                                            E(S, C − S) ≥ γkSk · kC − Sk.                                            (D1)

Imposing the restriction D = ∅ in the definition of subset optimality gives the property of uniform γ-density, restricting
S to consist of only one node gives the property of node optimality, and imposing the restriction S = C yields the
property of γ-separation. Uniform γ-density implies subpartition γ-density, which in turn implies γ-connectivity.
Subpartition γ-density also implies that individual nodes cannot be split from their community (but notice that this
is a weaker property than node optimality). Ordinary connectivity is implied by γ-connectivity, but not vice versa.
Obviously, any optimal partition is subset optimal, but not the other way around: a subset optimal partition is not
necessarily an optimal partition (see Fig. C.1(a) for an example).
   In the rest of this appendix, we show that the Leiden algorithm guarantees that the above properties hold for
partitions produced by the algorithm. The properties hold either in each iteration, in every stable iteration, or
asymptotically. The first two properties of γ-separation and γ-connectivity are guaranteed in each iteration of the
Leiden algorithm. We prove this in Appendix D 1. The next two properties of subpartition γ-density and node
optimality are guaranteed in every stable iteration of the Leiden algorithm, as we prove in Appendix D 2. Finally,
in Appendix D 3 we prove that asymptotically the Leiden algorithm guarantees the last two properties of uniform
γ-density and subset optimality.


                                          1.   Guarantees in each iteration

   In order to show that the property of γ-separation is guaranteed in each iteration of the Leiden algorithm, we first
need to prove some results for the MoveNodesFast function in the Leiden algorithm.
   We start by introducing some notation. The MoveNodesFast function iteratively evaluates nodes. When a node
is evaluated, either it is moved to a different (possibly empty) community or it is kept in its current community,
depending on what is most beneficial for the quality function. Let G = (V, E) be a graph, let P be a partition
of G, and let P 0 = MoveNodesFast(G, P ). We denote by P0 , . . . , Pr a sequence of partitions generated by the
MoveNodesFast function, with P0 = P denoting the initial partition, P1 denoting the partition after the first
evaluation of a node has taken place, and so on. Pr = P 0 denotes the partition after the final evaluation of a node
has taken place. The MoveNodesFast function maintains a queue of nodes that still need to be evaluated. Let Qs
be the set of nodes that still need to be evaluated after s node evaluations have taken place, with Q0 = V . Also, for
all v ∈ V , let Csv ∈ Ps be the community in which node v finds itself after s node evaluations have taken place.
   The following lemma states that at any point in the MoveNodesFast function, if a node is disconnected from the
rest of its community, the node will find itself in the queue of nodes that still need to be evaluated.
Lemma 2. Using the notation introduced above, for all v ∈ V and all s, we have v ∈ Qs or |Csv | = 1 or E(v, Csv −v) > 0.


Proof. We are going to prove the lemma for an arbitrary node v ∈ V . We provide a proof by induction. We observe
                                                                               v                  v
that v ∈ Q0 , which provides our inductive base. Suppose that v ∈ Qs−1 or |Cs−1   | = 1 or E(v, Cs−1 − v) > 0. This is
our inductive hypothesis. We are going to show that v ∈ Qs or |Csv | = 1 or E(v, Csv − v) > 0. If v ∈ Qs , this result is
obtained in a trivial way. Suppose therefore that v ∈/ Qs . We then need to show that |Csv | = 1 or E(v, Csv − v) > 0.
To do so, we distinguish between two cases.
  We first consider the case in which v ∈ Qs−1 . If v ∈ Qs−1 and v ∈ / Qs , node v has just been evaluated. We then
obviously have |Csv | = 1 or E(v, Csv − v) > 0. Otherwise we would have |Csv | > 1 and E(v, Csv − v) = 0, which would
                                                                                                                       19

mean that node v is disconnected from the rest of its community. Since node v has just been evaluated, this is not
possible.
   We now consider the case in which v ∈ / Qs−1 . Let u ∈ V be the node that has just been evaluated, i.e., u ∈ Qs−1
                                                                                                              v
and u ∈ / Qs . If node u has not been moved to a different community, then Ps = Ps−1 . Obviously, if |Cs−1        | = 1 or
       v
E(v, Cs−1  − v) > 0, we then have |Csv | = 1 or E(v, Csv − v) > 0. On the other hand, if node u has been moved to a
different community, we have (u, v) ∈/ E(G) or v ∈ Csu . To see this, note that if (u, v) ∈ E(G) and v ∈ / Csu , we would
have v ∈ Qs (following line 21 in Algorithm A.2). This contradicts our assumption that v ∈   / Qs , so that we must have
       / E(G) or v ∈ Csu . In other words, either there is no edge between nodes u and v or node u has been moved
(u, v) ∈
to the community of node v. In either case, it is not possible that the movement of node u causes node v to become
                                                                         v                   v
disconnected from the rest of its community. Hence, in either case, if |Cs−1 | = 1 or E(v, Cs−1 − v) > 0, then |Csv | = 1
          v
or E(v, Cs − v) > 0.                                                                                                    

  Using Lemma 2, we now prove the following lemma, which states that for partitions provided by the MoveNodes-
Fast function it is guaranteed that singleton communities cannot be merged with each other.
Lemma 3. Let G = (V, E) be a graph, let P be a partition of G, and let P 0 = MoveNodesFast(G, P ). Then for
all pairs C, D ∈ P 0 such that |C| = |D| = 1, we have ∆H(C 7→ D) = ∆H(D 7→ C) ≤ 0.
Proof. We are going to prove the lemma for an arbitrary pair of communities C, D ∈ P 0 such that |C| = |D| = 1.
We use the notation introduced above. If C, D ∈ Ps for all s, it is clear that ∆H(C 7→ D) = ∆H(D 7→ C) ≤ 0.
Otherwise, consider t such that C, D ∈ Ps for all s ≥ t and either C ∈
                                                                     / Pt−1 or D ∈  / Pt−1 . Without loss of generality,
we assume that C ∈  / Pt−1 and D ∈ Pt−1 . Consider v ∈ V such that C = {v}. After t − 1 node evaluations have taken
place, there are two possibilities.
   One possibility is that node v is evaluated and is moved to an empty community. This means that moving node v
to an empty community is more beneficial for the quality function than moving node v to community D. It is then
clear that ∆H(C 7→ D) = ∆H(D 7→ C) ≤ 0.
   The second possibility is that node v is in a community together with one other node u ∈ V (i.e. {u, v} ∈ Pt−1 )
and that this node u is evaluated and is moved to a different community. In this case, v ∈ Qt , as we will now show.
                                                                                                v
If (u, v) ∈ E(G), this follows from line 21 in Algorithm A.2. If (u, v) ∈/ E(G), we have |Ct−1    | = |{u, v}| = 2 and
        v
E(v, Ct−1 − v) = 0. It then follows from Lemma 2 that v ∈ Qt−1 . Since node v is not evaluated in node evaluation t
(node u is evaluated in this node evaluation), v ∈ Qt−1 implies that v ∈ Qt . If v ∈ Qt , at some point s ≥ t, node v is
evaluated. Since C, D ∈ Ps for all s ≥ t, keeping node v in its own singleton community C is more beneficial for the
quality function than moving node v to community D. This means that ∆H(C 7→ D) = ∆H(D 7→ C) ≤ 0.                      

  Lemma 3 enables us to prove that the property of γ-separation is guaranteed in each iteration of the Leiden
algorithm, as stated in the following theorem.
Theorem 4. Let G = (V, E) be a graph, let Pt be a flat partition of G, and let Pt+1 = Leiden(G, Pt ). Then Pt+1
is γ-separated.
Proof. Let G` = (V` , E` ) be the aggregate graph at the highest level in the Leiden algorithm, let P` be the initial
partition of G` , and let P`0 = MoveNodesFast(G` , P` ). Since we are at the highest level of aggregation, it follows
from line 4 in Algorithm A.2 that |P`0 | = |V` |, which means that |C| = 1 for all C ∈ P`0 . In other words, P`0 is a
singleton partition of G` . Lemma 3 then implies that for all C, D ∈ P`0 we have ∆H(C 7→ D) = ∆H(D 7→ C) ≤ 0.
Since Pt+1 = flat∗ (P`0 ), it follows that for all C, D ∈ Pt+1 we have ∆H(C 7→ D) = ∆H(D 7→ C) ≤ 0. Hence, Pt+1 is
γ-separated.                                                                                                       

   The property of γ-separation also holds after each iteration of the Louvain algorithm. In fact, for the Louvain
algorithm this is much easier to see than for the Leiden algorithm. The Louvain algorithm uses the MoveNodes
function instead of the MoveNodesFast function. Unlike the MoveNodesFast function, the MoveNodes function
yields partitions that are guaranteed to be node optimal. This guarantee leads in a straightforward way to the property
of γ-separation for partitions obtained in each iteration of the Louvain algorithm.
   We now consider the property of γ-connectivity. By constructing a tree corresponding to the decomposition of
γ-connectivity, we are going to prove that this property is guaranteed in each iteration of the Leiden algorithm.
Theorem 5. Let G = (V, E) be a graph, let Pt be a flat partition of G, and let Pt+1 = Leiden(G, Pt ). Then Pt+1
is γ-connected.
Proof. Let G` = (V` , E` ) be the aggregate graph at level ` in the Leiden algorithm, with G0 = G being the base graph.
We say that a node v ∈ V` is γ-connected if flat(v) is γ-connected. We are going to proceed inductively. Each node
in the base graph G0 is trivially γ-connected. This provides our inductive base. Suppose that each node v ∈ V`−1 is
                                                                                                                             20

γ-connected, which is our inductive hypothesis. Each node v ∈ V` is obtained by merging one or more nodes at the
preceding level, i.e. v = {u | u ∈ S} for some set S ⊆ V`−1 . If v consists of only one node at the preceding level, v is
immediately γ-connected by our inductive hypothesis. The set of nodes S is constructed in the MergeNodesSubset
function. There exists some order u1 , . . . , uk in which nodes are added to S. Let Si = {u1 , . . . , ui } be the set obtained
after adding node ui . It follows from line 38 in Algorithm A.2 that E(ui+1 , Si ) ≥ γkui+1 k · kSi k for i = 1, . . . , k − 1.
Taking into account that each ui is γ-connected by our inductive hypothesis, this implies that each set Si is γ-
connected. Since S = Sk is γ-connected, node v is γ-connected. Hence, each node v ∈ V` is γ-connected. This
also holds for the nodes in the aggregate graph at the highest level in the Leiden algorithm, which implies that all
communities in Pt+1 are γ-connected. In other words, Pt+1 is γ-connected.                                                     

  Note that the theorem does not require Pt to be connected. Even if a disconnected partition is provided as input
to the Leiden algorithm, performing a single iteration of the algorithm will give a partition that is γ-connected.


                                           2.   Guarantees in stable iterations

  As discussed earlier, the Leiden algorithm can be iterated until Pt+1 = Leiden(G, Pt ). Likewise, the Louvain
algorithm can be iterated until Pt+1 = Louvain(G, Pt ). We say that an iteration is stable if Pt+1 = Pt , in which
case we call Pt (or Pt+1 ) a stable partition.
  There is a subtle point when considering stable iterations. In order for the below guarantees to hold, we need to
ensure that H(Pt+1 ) = H(Pt ) implies Pt+1 = Pt . In both the Leiden algorithm and the Louvain algorithm, we
therefore consider only strictly positive improvements (see line 17 in Algorithm A.1 and line 18 in Algorithm A.2). In
other words, if a node movement leads to a partition that has the same quality as the current partition, the current
partition is preferred and the node movement will not take place. This then also implies that H(Pt+1 ) > H(Pt ) if
Pt+1 6= Pt .
  The Leiden algorithm guarantees that a stable partition is subpartition γ-dense, as stated in the following theorem.
Note that the proof of the theorem has a structure that is similar to the structure of the proof of Theorem 5 presented
above.

Theorem 6. Let G = (V, E) be a graph, let Pt be a flat partition of G, and let Pt+1 = Leiden(G, Pt ). If Pt+1 = Pt ,
then Pt+1 = Pt is subpartition γ-dense.

Proof. Suppose we have a stable iteration. Hence, Pt+1 = Pt . Let G` = (V` , E` ) be the aggregate graph at level
` in the Leiden algorithm, with G0 = G being the base graph. We say that a node v ∈ V` is subpartition γ-dense
if the set of nodes flat(v) is subpartition γ-dense. We first observe that for all levels ` and all nodes v ∈ V` we
have ∆H(v 7→ ∅) ≤ 0. To see this, note that if ∆H(v 7→ ∅) > 0 for some level ` and some node v ∈ V` , the
MoveNodesFast function would have removed node v from its community, which means that the iteration would
not have been stable. We are now going to proceed inductively. Since ∆H(v 7→ ∅) ≤ 0 for all nodes v ∈ V0 ,
each node in the base graph G0 is subpartition γ-dense. This provides our inductive base. Suppose that each node
v ∈ V`−1 is subpartition γ-dense, which is our inductive hypothesis. Each node v ∈ V` is obtained by merging one
or more nodes at the preceding level, i.e. v = {u | u ∈ S} for some set S ⊆ V`−1 . If v consists of only one node
at the preceding level, v is immediately subpartition γ-dense by our inductive hypothesis. The set of nodes S is
constructed in the MergeNodesSubset function. There exists some order u1 , . . . , uk in which nodes are added to
S. Let Si = {u1 , . . . , ui } be the set obtained after adding node ui . It follows from line 38 in Algorithm A.2 that
E(ui+1 , Si ) ≥ γkui+1 k · kSi k for i = 1, . . . , k − 1. Furthermore, line 37 in Algorithm A.2 ensures that ∆H(Si 7→ ∅) ≤ 0
for i = 1, . . . , k − 1. We also have ∆H(Sk 7→ ∅) ≤ 0, since Sk = S = v and since ∆H(v 7→ ∅) ≤ 0, as observed
above. Taking into account that each ui is subpartition γ-dense by our inductive hypothesis, this implies that each
set Si is subpartition γ-dense. Since S = Sk is subpartition γ-dense, node v is subpartition γ-dense. Hence, each node
v ∈ V` is subpartition γ-dense. This also holds for the nodes in the aggregate graph at the highest level in the Leiden
algorithm, which implies that all communities in Pt+1 = Pt are subpartition γ-dense. In other words, Pt+1 = Pt is
subpartition γ-dense.                                                                                                      

  Subpartition γ-density does not imply node optimality. It guarantees only that ∆H(v 7→ ∅) ≤ 0 for all v ∈ V , not
that ∆H(v 7→ D) ≤ 0 for all v ∈ V and all D ∈ P . However, it is easy to see that all nodes are locally optimally
assigned in a stable iteration of the Leiden algorithm. This is stated in the following theorem.

Theorem 7. Let G = (V, E) be a graph, let Pt be a flat partition of G, and let Pt+1 = Leiden(G, Pt ). If Pt+1 = Pt ,
then Pt+1 = Pt is node optimal.
                                                                                                                      21

Proof. Suppose we have a stable iteration. Hence, Pt+1 = Pt . We are going to give a proof by contradiction. Assume
that Pt+1 = Pt is not node optimal. There then exists a node v ∈ C ∈ Pt and a community D ∈ Pt (or D = ∅)
such that ∆H(v 7→ D) > 0. The MoveNodesFast function then moves node v to community D. This means that
Pt+1 6= Pt and that the iteration is not stable. We now have a contradiction, which implies that the assumption of
Pt+1 = Pt not being node optimal must be false. Hence, Pt+1 = Pt is node optimal.                                 
   In the same way, it is straightforward to see that the Louvain algorithm also guarantees node optimality in a stable
iteration.
   When the Louvain algorithm reaches a stable iteration, the partition is γ-separated and node optimal. Since the
Louvain algorithm considers only moving nodes and merging communities, additional iterations of the algorithm will
not lead to further improvements of the partition. Hence, in the case of the Louvain algorithm, if Pt+1 = Pt , then
Pτ = Pt for all τ ≥ t. In other words, when the Louvain algorithm reaches a stable iteration, all future iterations will
be stable as well. This contrasts with the Leiden algorithm, which may continue to improve a partition after a stable
iteration. We consider this in more detail below.


                                             3.   Asymptotic guarantees

  When an iteration of the Leiden algorithm is stable, this does not imply that the next iteration will also be stable.
Because of randomness in the refinement phase of the Leiden algorithm, a partition that is stable in one iteration
may be improved in the next iteration. However, at some point, a partition will be obtained for which the Leiden
algorithm is unable to make any further improvements. We call this an asymptotically stable partition. Below, we
prove that an asymptotically stable partition is uniformly γ-dense and subset optimal.
  We first need to show what it means to define asymptotic properties for the Leiden algorithm. The Leiden algorithm
considers moving a node to a different community only if this results in a strict increase in the quality function. As
stated in the following lemma, this ensures that at some point the Leiden algorithm will find a partition for which it
can make no further improvements.
Lemma 8. Let G = (V, E) be a graph, and let Pt+1 = Leiden(G, Pt ). There exists a τ such that Pt = Pτ for all
t ≥ τ.
Proof. Only strict improvements can be made in the Leiden algorithm. Consequently, if Pt+1 6= Pt , then Pt+1 6= Pt0
for all t0 ≤ t. Assume that there does not exist a τ such that Pt = Pτ for all t ≥ τ . Then for any τ there exists a
t > τ such that Pt 6= Pt0 for all t0 < t. This implies that the number of unique elements in the sequence P0 , P1 , . . .
is infinite. However, this is not possible, because the number of partitions of G is finite. Hence, the assumption that
there does not exist a τ such that Pt = Pτ for all t ≥ τ is false.                                                    
 According to the above lemma, the Leiden algorithm progresses towards a partition for which no further improve-
ments can be made. We can therefore define the notion of an asymptotically stable partition.
Definition 11. Let G = (V, E) be a graph, and let Pt+1 = Leiden(G, Pt ). We call Pτ asymptotically stable if
Pt = Pτ for all t ≥ τ .
  We also need to define the notion of a minimal non-optimal subset.
Definition 12. Let G = (V, E) be a graph, and let P be a partition of G. A set S ⊆ C ∈ P is called a non-optimal
subset if ∆H(S 7→ D) > 0 for some D ∈ P or for D = ∅. A set S ⊆ C ∈ P is called a minimal non-optimal subset if
S is a non-optimal subset and if there does not exist a non-optimal subset S 0 ⊂ S.
  The following lemma states an important property of minimal non-optimal subsets.
Lemma 9. Let G = (V, E) be a graph, let P be a partition of G, and let S ⊆ C ∈ P be a minimal non-optimal
subset. Then {S} is an optimal partition of the subgraph induced by S.
Proof. Assume that {S} is not an optimal partition of the subgraph induced by S. There then exists a set S1 ∈ S
such that

                                             E(S1 , S2 ) − γkS1 k · kS2 k < 0,                                      (D2)

where S2 = S − S1 . Let D ∈ P or D = ∅ such that ∆H(S → D) > 0. Hence,

                               E(S, D) − γkSk · kDk > E(S, C − S) − γkSk · kC − Sk.                                 (D3)
                                                                                                                              22

Because S is a minimal non-optimal subset, S1 and S2 cannot be non-optimal subsets. Therefore, ∆H(S1 → D) ≤ 0
and ∆H(S2 → D) ≤ 0, or equivalently,
                              E(S1 , D) − γkS1 k · kDk ≤ E(S1 , C − S1 ) − γkS1 k · kC − S1 k                              (D4)

and

                              E(S2 , D) − γkS2 k · kDk ≤ E(S2 , C − S2 ) − γkS2 k · kC − S2 k.                             (D5)
It then follows from Eqs. (D4) and (D5) that
                                                                                    
         E(S, D) − γkSk · kDk = E(S1 , D) − γkS1 k · kDk + E(S2 , D) − γkS2 k · kDk
                                                                                                          
                              ≤ E(S1 , C − S1 ) − γkS1 k · kC − S1 k + E(S2 , C − S2 ) − γkS2 k · kC − S2 k .
This can be written as
                                                                                                             
                E(S, D) − γkSk · kDk ≤        E(S1 , C − S) + E(S1 , S2 ) − γkS1 k · kC − Sk − γkS1 k · kS2 k
                                                                                                             
                                            + E(S2 , C − S) + E(S2 , S1 ) − γkS2 k · kC − Sk − γkS2 k · kS1 k
                                        =     E(S, C − S) + 2E(S1 , S2 ) − γkSk · kC − Sk − 2γkS1 k · kS2 k.
Using Eq. (D2), we then obtain
                                 E(S, D) − γkSk · kDk < E(S, C − S) − γkSk · kC − Sk.
However, this contradicts Eq. (D3). The assumption that {S} is not an optimal partition of the subgraph induced by
S is therefore false.                                                                                            
  Building on the results for non-decreasing move sequences reported in Appendix C 1, the following lemma states
that any minimal non-optimal subset can be found by the MergeNodeSubset function.
Lemma 10. Let G = (V, E) be a graph, let P be a partition of G, and let S ⊆ C ∈ P be a minimal non-optimal
subset. Let Prefined = MergeNodesSubset(G, {{v} | v ∈ V }, C). There then exists a move sequence in the
MergeNodesSubset function such that S ∈ Prefined .
Proof. We are going to prove that there exists a move sequence P0 , . . . , P|C| in the MergeNodesSubset function
such that S ∈ P|C| . The move sequence consists of two parts, P0 , . . . , P|S| and P|S| , . . . , P|C| . In the first part, each
node in S is considered for moving. In the second part, each node in C − S is considered for moving. Note that in the
MergeNodesSubset function a node can always stay in its own community when it is considered for moving. We
first consider the first part of the move sequence P0 , . . . , P|C| . Let P0 , . . . , P|S| be a non-decreasing move sequence
such that P0 = {{v} | v ∈ V } and S ∈ P|S| . To see that such a non-decreasing move sequence exists, note that
according to Lemma 9 {S} is an optimal partition of the subgraph induced by S and that according to Theorem 1 an
optimal partition can be reached using a non-decreasing move sequence. This non-decreasing move sequence consists
of |S| − 1 moves. There is one node in S that can stay in its own community. Note further that each move in the
move sequence P0 , . . . , P|S| satisfies the conditions specified in lines 34 and 37 in Algorithm A.2. This follows from
Definition 12. In the second part of the move sequence P0 , . . . , P|C| , we simply have P|S| = . . . = P|C| . Hence, each
node in C − S stays in its own community. Since S ∈ P|S| , we then also have S ∈ P|C| .                                        
   As long as there are subsets of communities that are not optimally assigned, the MergeNodesSubset function can
find these subsets. In the MoveNodesFast function, these subsets are then moved to a different community. In this
way, the Leiden algorithm continues to identify better partitions. However, at some point, all subsets of communities
are optimally assigned, and the Leiden algorithm will not be able to further improve the partition. The algorithm has
then reached an asymptotically stable partition, and this partition is also subset optimal. This result is formalized in
the following theorem.
Theorem 11. Let G = (V, E) be a graph, and let P be a flat partition of G. Then P is asymptotically stable if and
only if P is subset optimal.
Proof. If P is subset optimal, it follows directly from the definition of the Leiden algorithm that P is asymptotically
stable. Conversely, if P is asymptotically stable, it follows from Lemma 10 that P is subset optimal. To see this,
assume that P is not subset optimal. There then exists a community C ∈ P and a set S ⊂ C such that S is a
minimal non-optimal subset. Let Prefined = MergeNodesSubset(G, {{v} | v ∈ V }, C). Lemma 10 states that there
exists a move sequence in the MergeNodesSubset function such that S ∈ Prefined . If S ∈ Prefined , then S will be
moved from C to a different (possibly empty) community in line 3 in Algorithm A.2. However, this contradicts the
asymptotic stability of P . Asymptotic stability therefore implies subset optimality.                                
                                                                                                                    23

  Since subset optimality implies uniform γ-density, we obtain the following corollary.
Corollary 12. Let G = (V, E) be a graph, and let P be a flat partition of G. If P is asymptotically stable, then P
is uniformly γ-dense.


                                           Appendix E: Bounds on optimality

  In this appendix, we prove that the quality of a uniformly γ-dense partition as defined in Definition 9 in Appendix D
provides an upper bound on the quality of an optimal partition.
  We first define the intersection of two partitions.
Definition 13. Let G = (V, E) be a graph, and let P1 and P2 be flat partitions of G. We denote the intersection of
P1 and P2 by P = P1 u P2 , which is defined as
                                      P = {C ∩ D | C ∈ P1 , D ∈ P2 , C ∩ D 6= ∅}.                                 (E1)

   The intersection of two partitions consists of the basic subsets that form both partitions. For S, R ∈ P = P1 u P2 ,
            P                                                                           P
we write S ∼1 R if there exists a community C ∈ P1 such that S, R ⊆ C. Hence, if S ∼1 R, then S and R are subsets
                                                               P                            P
of the same community in P1 . Furthermore, for S 6= R, if S ∼1 R, then we cannot have S ∼2 R, since otherwise S and
                                                           P         P                    P         P
R would have formed a single subset. In other words, S ∼1 R ⇒ S 2 R and similarly S ∼2 R ⇒ S 1 R.
   The following lemma shows how the difference in quality between two partitions can easily be expressed using the
intersection.
Lemma 13. Let G = (V, E) be a graph, let P1 and P2 be flat partitions of G, and let P = P1 u P2 be the intersection
of P1 and P2 . Then
                                     1 X                      1 X                           
                 H (P2 ) − H (P1 ) =      E(S, R) − γkSk · kRk −          E(S, R) − γkSk · kRk .              (E2)
                                     2 P                           2 P
                                           2                                  1
                                          S ∼R                              S ∼R
                                          S6=R                              S6=R



Proof. For any community C ∈ Pk (k = 1, 2),
                                                  X                 1 X
                                      E(C, C) =         E(S, S) +       E(S, R)
                                                                    2
                                                  S∈P                S,R∈P
                                                  S⊆C                S,R⊆C
                                                                      S6=R

and
                                             X   
                                          kCk    kSk    1 X
                                              =       +     kSk · kRk.
                                           2      2     2
                                                 S∈P                S,R∈P
                                                 S⊆C                S,R⊆C
                                                                     S6=R

We hence obtain
                               X               
                                                  kCk
                                                      
                    H (Pk ) =       E(C, C) − γ
                                                   2
                              C∈Pk
                                                                                                
                                                                                             
                                X X                 
                                                        kSk
                                                           
                                                                1 X                           
                           =             E(S, S) − γ         +         [E(S, R) − γkSk · kRk]
                                                        2      2                             
                               C∈Pk  S∈P                         S,R∈P                       
                                     S⊆C                              S,R⊆C
                                                                       S6=R
                               X            
                                              kSk
                                                 
                                                      1 X
                           =     E(S, S) − γ        +     [E(S, R) − γkSk · kRk] .
                                               2      2 P
                               S∈P                              k
                                                              S ∼R
                                                              S6=R

The difference H(P2 ) − H(P1 ) then gives the desired result.                                                        
                                                                                                                    24

   The above lemma enables us to prove the following theorem, stating that the quality of a uniformly γ-dense partition
is not too far from optimal. We stress that this theorem applies only to unweighted graphs.

Theorem 14. Let G = (V, E) be an unweighted graph, let P be a uniformly γ-dense partition of G, and let P ∗ be
an optimal partition of G. Then

                                                                         1 X
                                       H(P ∗ ) − H(P ) ≤ (1 − γ)             E(C, D).                             (E3)
                                                                         2
                                                                          C,D∈P
                                                                           C6=D



                                                                          P∗
Proof. Let P 0 = P u P ∗ . Consider any S, R ∈ P 0 such that S ∼ R. Because the graph G is unweighted, we have
kSk · kRk ≥ E(S, R). It follows that

                                        E(S, R) − γkSk · kRk ≤ (1 − γ)E(S, R).

Furthermore, for any community C ∈ P , the number of edges connecting this community with other communities is
E(C, V − C). We therefore have
                                              X X
                                                           E(S, R) ≤ E(C, V − C).
                                              S⊆C    P∗
                                                    R∼S
                                                    R6=S

                         P∗               P
To see this, note that R ∼ S implies R  S, so that R 6⊆ C. For any C ∈ P , we then obtain
                  X X                               X X
                          [E(S, R) − γkSk · kRk] ≤          (1 − γ)E(S, R) ≤ (1 − γ)E(C, V − C).
                 S⊆C    P∗                                  S⊆C    P∗
                       R∼S                                        R∼S
                       R6=S                                       R6=S


By summing over all C ∈ P , this gives
                               X                                     X
                                    [E(S, R) − γkSk · kRk] ≤ (1 − γ)   E(C, D).
                                 P∗                                            C,D∈P
                                S ∼R                                            C6=D
                                S6=R


Furthermore, because P is uniformly γ-dense, we have
                                        X
                                             [E(S, R) − γkSk · kRk] ≥ 0.
                                               P
                                              S ∼R
                                              S6=R


Using these results, Eq. (E3) follows from Lemma 13.                                                                 

  For weighted graphs, an upper bound analogous to Eq. (E3) is
                                                             γ1 X
                                      H (P ∗ ) − H (P ) ≤ 1 −       E(C, D),                                      (E4)
                                                              w̄ 2
                                                                           C,D∈P


where w̄ = maxi,j wi,j is the maximum edge weight.
  For modularity instead of CPM, the upper bound for unweighted graphs in Eq. (E3) needs to be adjusted by
rescaling the resolution parameter by 2m. This gives
                                                              γ 1 X
                                      H (P ∗ ) − H (P ) ≤ 1 −         E(C, D).                                    (E5)
                                                              2m 2
                                                                           C,D∈P
                                                                            C6=D


The approximation factor of modularity cannot be multiplicative [31], and indeed our bound is additive. Depending
on the partition P , our bound may be better than the bound provided by an SDP algorithm [31].
                                                                                                                    25

  Note that the bound inhEq. (E3) reducesithe trivial bound of (1−γ)m by γ times the number of missing links within
communities, i.e., γ C kCk     − E(C, C) . To see this, note that m = C E(C, C) + 12 C6=D E(C, D). Starting
                    P                                                  P               P
                           2
from Eq. (E3), we then obtain
                                                   1 X
                       H(P ∗ ) ≤ H(P ) + (1 − γ)       E(C, D)
                                                   2
                                                     C,D∈P
                                                      C6=D
                                  X                
                                                     kCk
                                                                                X
                                =       E(C, C) − γ          + (1 − γ)m − (1 − γ)     E(C, C)
                                                      2
                                  C∈P                                             C∈P
                                               X kCk                
                                = (1 − γ)m − γ               − E(C, C) .
                                                        2
                                               C∈P

  Finally, Theorem 14 provides a bound on the quality of the optimal partition for a given uniformly γ-dense partition,
but it does not provide an a priori bound on the minimal quality of a uniformly γ-dense partition. Finding such an
a priori bound remains an open problem.
