## Abstract

Broad aim: To represent how a collectivity of agents contribute to shared semantic artefacts.
Specific requirements (short form):

1. Allows a representation of both the events (interventions) and the resulting aggregate artefacts (Documents, Conversations, Topics)
   1. Events can be cryptographically signed, and/or provided in anonymized format.
2. Anything needs to be addressable (Topic mapping model)
   1. In particular, the system needs to allow addressing higher order structures. It is not a graph but a recursive hypergraph.
   2. Because artefacts evolve in time, topic references include a timestamp
   3. Evolution of topics will often lead to a fork or merge event, where the topic identity is made obsolete.
3. Agnostic to the specific knowledge representation employed
   1. A spectrum of informal (natural language) and formal representation of interventions
   2. Progressive, a posteriori formalization. Requires annotation capabilities.
   3. Provide a base meta-modeling language based on frames
4. Agnostic to mechanisms that maintain aggregate semantic artefacts based on events
   1. Some events indicate opinions about existing knowledge (votes) rather than contributing new knowledge. Aggregation strategies will differ.
   2. Always maintain separately the set of proposed vs accepted alterations to a semantic artefact and the set. Acceptance criteria are community-specific but must be explicit.

## Rationale

### Events and aggregates

Collective intelligence is a form of coordinated action based on iteratively improving the store of common knowledge. This common knowledge can take the form of artefacts such as natural language documents, or formal knowledge artifacts such as knowledge graphs (and maybe someday conversational artefacts.) These synthetic documents are the result of an iterative process, often taking the forms of conversations; records of those conversations can also be considered as artefacts of the process. (They are less directly useful for taking decisions, being less synthetic, but are useful to research and improve the iteration loop itself.)

As such, we believe that a shared data representation should concern itself both with the events that constitute the iterative process and the artefacts that derive from that process. Also, the aim of interoperability is to ensure the contribution of an ecosystem of CI tools to contribute to the conversation, and as such they need to be aware of the process as it happens. Hence, we believe that an event sourcing architecture is appropriate. Such architectures also have the benefit of scaling for large collective process, allowing knowledge federation.

### Topic mapping

A characteristic of informal language is that anything that can be thought about can become a topic of discussion. This characteristic should be conserved in formal models. In particular, the graph representation of nodes precludes making reference to links, eg when describing trade-offs. We are expanding on the formalism of topic maps, which allow this richer representation.

Another, less fortunate characteristic of natural language is that words refer to concepts whose understanding is not perfectly shared between epistemic communities, and moreover evolves in time. In some cases, we can counteract this with references grounded in catalogues or ontologies; but this does not cover more abstract concepts, or attempts to interpret informal language. We propose that topics that represent a concept be allowed to have a description that can vary in time; so each topic reference should include a timestamp. When the concept evolves significantly, the topics that refer to this definition should be marked as potentially obsolete and in need of updates.

What does it mean for a topic to evolve significantly? It is basically when somebody contends that the topic could be interpreted in multiple explicitly distinct ways. If that distinction is adopted by a community, they will replace references to the original topic by references to one of the specified more distinct topics. Thus, the topic meaning's branches in alternative versions, which we call a fork. (In the case where another form of significant change is proposed, we expect someone who relies on the older meaning to eventually propose a retrospective fork.)

### Formal concept representation

There will be multiple tools, with different data formats for the formal representation of discourse. We believe that we should be flexible in two ways: First, by choosing a base representation that is maximally flexible, and second by putting even that representation in an optional layer of the specification.

Nonetheless, as a first implementation, we believe we can express a large number of formal representations using a frame formalism. Each statement is a frame, with named slots that contain topic references to other topics (which may themselves be described as frames, natural language, or both) or sets of topics. Some frames entail implicit subframes. Each frame type should be described independently using a meta-language (probably derived from OWL.)

Well-defined claims, especially in the form of formal statements, are often the end result of an interactive negotiation process; we believe that it is important for the formalism to make it explicit when a formal statement intends to interpret, or make more precise, a natural language statement, or a less precise formal statement. This can require text references (using the processes of WebAnnotation) and/or precise sub-topic references (i.e. a reference, not only to a frame, but to how a specific topic occupies a specific role in another frame.)

### Aggregate opinions

Collective intelligence is not only adding and specifying knowledge, it is also taking decisions. Some of the decisions are about actions to be taken, others are about deciding between alternative theories, others are about the best process to take decisions. In all cases, members of a community express preferences and the community uses some aggregation method (consensus, majority rule, non-dissent, etc.) to achieve a decision. As such, for any topic, we must distinguish proposals from knowledge elements vetted by the community process. In the context of federated knowledge, there is no agreed-upon process, so what we have is a set of statistics about opinions across communities.

In either case, there are multiple axes on which one can have an opinion: For example, a decision may involve tradeoffs between the criteria of quality, timeliness and cost, each of which can be subject to an estimation process. Any voting process should be explicit on the criteria being addressed, and the decision process that will act on the aggregated opinions.



## Data representation

At json level, layers:

### Knowledge events

1. Author
2. Timestamp (understood to be local to a system capable of ordering events)
3. core content: (maybe more than one of these)
   1. If informal: Natural language
   2. If formal: description of the content, including
      1. Reference to the frame description (below)
   3. If published: A URL to the current representation
   4. If large: A snapshot reference, probably as a CID.
   5. If part of a conversation: References to other artefacts (eg previous post in thread)
4. List of affected topics (i.e. topics whose understanding will be altered by this)
   1. Last known event for each of those topics
   2. Mention whether this event aims to supersede a previous event
      * This could be a separate voting event?
5. crypto signature (optional)

### Voting events

1. Author
2. vote content
   1. topic being voted
   2. vote type (reference to description of vote semantics)
   3. vote value
   4. reference to another event being overridden (if changing vote)
3. crypto signature (optional)

### Frame definition

1. Frame type name
2. Reference to frame meta-model (constant to start with)
3. Roles
   1. Role name
   2. Cardinality
   3. Constraints on role actors, such as frame type
4. Implicit subframes
   1. With constraints on role identity between main frame and subframes

### Aggregate topic representation

1. Identifier (non-semantic)
2. Status: current, needs review, replaced by the following fork/merge node
3. Aggregate core content
   1. I.e. a list of elementary contents that are considered to jointly contribute to the understanding of a concept
4. Pointer to the last event that contributed to the aggregate topic (chained list)
5. List of topics included in the definition
   1. Last known event for each of those topics
6. on demand: Aggregate opinions
   1. Each aggregate should refer to the vote type above, and to a description of the aggregation method.
7. on demand: List of contributors (owners???)
8. on demand: Back references
