![Hi, I'm Bharath. A simulated Franka Panda arm moves an orange block between two spots on a table.](./assets/bharath.gif)

<p align="center">
  <a href="https://bharathperni.dev/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://in.linkedin.com/in/perni-bharath-raghavendra-522529265"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="mailto:pernibharath15@gmail.com"><strong>Email me</strong></a>
</p>

I'm Bharath, a computer science student at ITM Skills University. I build AI agents and backend systems. Lately, I've been using my webcam as a robot controller.

## About that orange block

The banner shows a scripted pick-and-place loop I put together with my **Franka Panda controller in MuJoCo**. I can also drive the arm by hand. MediaPipe tracks my fingers, inverse kinematics moves the arm, and a pinch closes the gripper.

The fun part was figuring out what happens when my hand leaves the frame. The arm holds its target, and I can reach back in from a different angle without making it jump.

My next experiment is with **reinforcement learning (RL)**. Can the arm learn to pick up the block when I change its starting position every time?

## AI projects

| Project | What I built |
| --- | --- |
| [**Aravalli**](https://github.com/bharath-541/aravalli-permission-aware-rag) | Permission-aware RAG for engineering documents. On 300 synthetic queries, moving the permission filter from the top 20 results into Qdrant's vector search raised Recall@5 from **35.7% to 97.3%**. |
| [**Memory Lab**](https://github.com/bharath-541/langgraph-web-ui-chat) | A LangGraph agent that remembers preferences like “show me examples in Python” across chats. Its temporary notes expire after 30 minutes. |
| [**Echo**](https://github.com/bharath-541/prompt-reducer) | A browser extension that shortens prompts locally with LLMLingua-2 and shows how many tokens you saved. |

## Working with users

I co-founded [**Tibzee**](https://tibzee-landing-react.vercel.app/), a preschool app we piloted with teachers. On the attendance screen, everyone starts as present. If two kids are absent in a class of 30, the teacher marks just two names.

As an AI and backend intern at **AyuApp Health**, I built APIs for sharing health records with consent and sped up video OCR by processing frames in parallel.

I'm drawn to **forward-deployed engineering (FDE)** because I like sitting down with users, seeing where they get stuck, and building something they can try right away.

![A pixel robot carries the orange block past tools I use, including Python, FastAPI, Django, LangGraph, Qdrant, Docker and MuJoCo.](./assets/tools.gif)
