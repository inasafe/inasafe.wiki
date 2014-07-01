This document explains how to write an RFC.

# What is an RFC?

RFC is an acronym for 'Request for Comments'. It is a social device use to float and polish an idea prior to implementation. It provides a basic description of a problem, proposed implementation with high (and sometimes low) level detail, an a roadmap for seeing the implementation move from idea to reality.

RFC's should be typically be reserved for 'big ticket' items where the implementation path is perhaps not clear from the outset and the problem needs to be systematically deconstructed in order to arrive at a viable solution.

An RFC should not be used for bug reports or trivial discussions - the overhead of compiling an RFC does not justify it.

# How to write an RFC

RFC's should be written on the issue tracker and should consist of the following key elements:

* **Title**: The title should be prefixed with 'RFC' and should be succinct and explanatory. e.g. `RFC: Implementation of a new Impact Function plugin loader`. Using the 'RFC' acronym in the title will allow us to easily search for past and present RFC's.

* **Problem statement**: The problem statement should be annotated with the markdown heading `#Problem` which should should be followed by one or more paragraphs that describe the problem that the RFC intends to address. An RFC should not consist only of a problem statement (use a standard issue for that). The problem statement should be written in clinical, non-emotive language. For example this would be a bad problem statement: `The new Impact Function loader is broken and sucks and makes me look bad at training courses.` While these statements may be true, for an RFC we need rather a factual assessment e.g. `The new impact function loader regularly fails (see Issues #1, #2, #5). We need to implement a new plugin loading mechanism which is robust and will work well on all platforms.`

* **Duration:** The duration section should be annotated with the markdown heading `# Duration`. Each RFC should express a duration during which the commenting period can take place. At the end of this deadline the decision may be made to extend the deadline if time is needed for further investigation  or discussion. When an RFC is extended the extension should be appended and annotated as per the example below: 

```
# Duration

1 August 2014 (extended by @timlinux by agreement on the inasafe-dev mailing list)
30 July 2014
```

* **Proposer(s)**: This section should be annotated by the `# Proposer` heading. It should be followed by a bullet list of one or more persons who have developed the RFC. e.g.

```
# Proposers

* Tim Sutton
* Charlotte Morgan
```

# **Detail**: This is a free-form section that should be annotated with the `# Detail` heading

