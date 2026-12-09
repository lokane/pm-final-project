# AI Synthesis, Product Health & Insights Summary (Module 2)

## Responses
- **Moment of misery / red flag #1 (e.g., “user gave up after 3 tries”):** Hard to justify decisions because don't have background or data sources
- **Moment of misery / red flag #2:** When the AI tool doesn't have good data, it fills in its own, making assumptions that the user can't see (and does so silently)
- **Moment of misery / red flag #3:** The MCP uses jargon that the user doesn't understand
- **Product Health & Insights Summary (the AI's output):** Product Health & Insights Summary: O@W MCP for Job Descriptions
Executive Summary

When the O@W MCP connects and returns data, users find real value in it, especially the list of roles workers move in from, which gives recruiters evidence they say they never had before. That value is undercut by failures the user can't see: connections that fail without an error, and answers that quietly mix O@W data with AI-written text or web sources. As a result, users can't trust or defend what they post. Across five sessions, the main risk is not that the product breaks but that it fails silently, so users either fall back to degree-based job descriptions or stop using the tool.

Thematic Synthesis
Technical Stability and Setup

Getting connected is slow and manual, and when the connection fails, nothing tells the user. The participant who hit this said it was worse than having no tool, because she spent an hour drafting on what she believed was O@W data. A related concern came from a platform evaluator: questions about per-call cost and which model is required could not be answered during the session.

Critical: The connection failed with no error message. The user drafted a full job description without O@W data and didn't know until later (P5).
Critical: Because of that silent failure, a team lead is holding back rollout to her 12-person team until the tool reports when it isn't working (P5).
High: Access depends on a manual API key request, which took two days to fulfill (P5).
Medium: Per-call cost and model requirements for embedding the tool in a platform are unknown (P4).
Data Trust and Provenance

This is the most common theme. Users need to trace every requirement in a posting to a source they can defend to a hiring manager, compliance or legal. When answers blend O@W data, AI-written text and outside sources without clear labels, users throw out the output and fall back to old postings.

Critical: A hiring manager couldn't tell which skill statements came from O@W data and which the AI wrote, so she deleted the skills section and ended up with a posting "basically" the same as the old one (P3).
Critical: Without the MCP, a recruiter tried three times to get an AI tool to drop a degree requirement. She couldn't verify the "equivalent experience" it suggested, gave up and posted "Bachelor's degree preferred" (P1).
High: When the question needed local data, the assistant switched from O@W data to a web search of BLS data without saying so up front. The evaluator flagged that clients would mistake those numbers for O@W's (P4).
Medium: O*NET is used as a fallback reference, but its "typical education" field reinforces degree requirements instead of supporting their removal (P1).
Comprehension and Usability

Users who get data back often can't read it or explain it. Occupation codes and O@W's own terms appear without explanation, which leads to wrong choices and leaves users unable to justify the output to others.

High: A user read an occupation code as a worker count and picked the wrong occupation from three matches (P2).
High: "Proven pathway" and "similarly skilled" appeared without definitions, so the user couldn't explain the draft to her manager (P2).
Medium: First-time users needed a walkthrough and said they would keep using it only if someone set it up for them (P2).
Data Coverage and Relevance

Users' questions go beyond what the data covers. National-only data raises doubts for employers who hire in specific states, and the lack of demographic data leaves out a check that platform clients commonly ask about.

High: National data left a user unsure whether the results applied to the two states where her company hires (P2).
High: No geographic data was available for a request about a specific metro area, which led to the silent switch to web data described above (P4).
Medium: No gender data was available to support gender-neutral wording checks, which the evaluator called "half of what our clients ask for" (P4).
Positive Signals
The list of roles people move in from was the most valued output. Two participants said it let them name experience that should count, such as truck drivers applying for dispatcher roles (P2, P5).
Local labor market figures (location quotient) impressed the platform evaluator, though they came from web data rather than the MCP (P4).
Minor Technical Debt

Low: An ATS integration and salary range suggestions were mentioned as wishes (P1), and the national-data caveat appears only at the end of a draft rather than up front (P2).
- **Did the AI catch the specific moment of misery / pain point you found in Step 1?:** Yes
- **Did it smooth over a critical frustration into a generic bullet point?:** It highlighted things I wouldn't have highlighted as important, and it differentiated between things that are really ultimately the same pain point.
- **Did the AI try to suggest features or a roadmap despite the constraints?:** No
- **Logic leak / hallucination #1 (e.g., “AI suggested a new search bar feature, roadmap leak”):** The AI assumed regional data came from the web, but it really comes directly from the MCP
- **Logic leak / hallucination #2:** The AI focused on gender-neutral wording checks, which is not the main area of focus for our intervention
