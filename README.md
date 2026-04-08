# Smart Meeting Scheduler OpenEnv

**TL;DR: A reproducible OpenEnv environment for evaluating AI agents on multi-agent meeting scheduling with real-world constraints and negotiation.**

**Version: v1.0 (OpenEnv Round 1 Submission)**

A real-world environment for training AI agents to solve multi-agent meeting scheduling with constraints such as availability, priorities, timezones, and business rules.

Includes:
- 3 difficulty levels (easy → hard)
- Multi-agent negotiation (proposals, consensus, disagreement)
- Deterministic graders (0.0–1.0 scoring)
- Reproducible baseline agents
- Dockerized deployment

## Multi-Agent Coordination

Instead of single-agent optimization, this environment simulates **real-world multi-agent negotiation** where multiple participants:

- **Propose meeting times** with justifications based on their preferences
- **Respond to proposals** from other agents with acceptance/rejection
- **Reach consensus** through iterative negotiation or accept coordinator decisions
- **Handle disagreement** with fairness penalties for prolonged conflicts

This models realistic enterprise coordination where meeting times emerge from **negotiation between multiple stakeholders**, not just optimization by a single scheduler.

This environment models multi-agent negotiation, a core challenge in real-world AI systems involving coordination, consensus-building, and conflict resolution.

## Overview

This environment challenges AI agents to solve real-world corporate scheduling problems including:
- Coordinating availability across multiple participants
- Resolving scheduling conflicts
- Optimizing meeting times based on preferences and priorities
- Managing timezone differences for global teams
- Balancing efficiency with participant satisfaction

## Environment Description

### Real-World Utility

Meeting scheduling is a universal coordination problem in organizations, consuming significant time and resources annually. This environment provides a realistic simulation that can be used to train and evaluate AI agents for:
- Executive assistants and scheduling automation
- Calendar management systems
- Resource optimization platforms
- Corporate productivity tools

### Action Space

Agents can perform the following actions:

1. **list_meetings** - View all pending and scheduled meetings
2. **check_availability** - Check availability for specific participants
3. **get_participant_info** - Get detailed information about a participant
4. **propose_time** - Propose a time slot for a meeting
5. **schedule_meeting** - Schedule a meeting at proposed time
6. **reschedule_meeting** - Reschedule an existing meeting
7. **cancel_meeting** - Cancel a scheduled meeting

### Observation Space

Observations include:
- Current time and date
- List of all participants with their constraints
- Pending meetings requiring scheduling
- Already scheduled meetings
- Results of previous actions
- Availability information when requested
- Participant preferences and constraints

### Grading System

Each task includes a deterministic grader that evaluates agent performance on a 0.0-1.0 scale based on:

- **Scheduling Success**: Percentage of meetings successfully scheduled
- **Efficiency**: Number of steps used relative to optimal
- **Conflict Resolution**: Ability to avoid scheduling conflicts
- **Preference Satisfaction**: How well participant preferences are met
- **Priority Handling**: Success with high-priority meetings

**All graders are deterministic and produce consistent scores for identical inputs, ensuring fair and reproducible evaluation.**

Running the baseline 3 times produces identical scores (seed=42).

### Reward Function

The reward function provides meaningful feedback throughout the episode:

- **Base Reward**: +0.5 for successful scheduling actions
- **Efficiency Bonus**: Up to +0.3 for optimal scheduling
- **Preference Satisfaction**: Up to +0.2 for respecting participant preferences
- **Conflict Penalty**: -0.1 per conflict detected
- **Invalid Action Penalty**: -0.1 for malformed actions

## Tasks

### Easy Task: Two People Scheduling
- **Participants**: 2 people
- **Meetings**: 1 meeting
- **Constraints**: Basic availability only
- **Time Limit**: 20 steps
- **Success Threshold**: 70% score

### Medium Task: Team Scheduling
- **Participants**: 4-5 people
- **Meetings**: 2-3 meetings
- **Constraints**: Preferences and priorities
- **Time Limit**: 40 steps
- **Success Threshold**: 60% score

### Hard Task: Global Scheduling
- **Participants**: 6-8 people
- **Meetings**: 4-5 meetings
- **Constraints**: Timezones, preferences, and priorities
- **Time Limit**: 60 steps
- **Success Threshold**: 50% score

## Installation and Setup

### Prerequisites

- Python 3.11+
- Docker (for containerized deployment)
- OpenAI API key or Hugging Face token

### Local Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd smart-meeting-scheduler
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Install the package:
```bash
pip install -e .
```

### Environment Variables

Set the following environment variables:

```bash
export OPENAI_API_KEY="your-openai-api-key"
export HF_TOKEN="your-hf-token-or-api-key"
export API_BASE_URL="https://api.openai.com/v1"
export MODEL_NAME="gpt-4o-mini"
```

## Usage

### Running the Environment

1. **Start the server**:
```bash
python server/app.py
```

2. **Run baseline inference**:
```bash
# Run easy task
python inference.py

# Run specific task
TASK_NAME=medium python inference.py

# Run all tasks
TASK_NAME=all python inference.py
```

### Docker Deployment

**One-line setup:**
```bash
docker build -t scheduler . && docker run -p 8000:8000 scheduler
```

**With environment variables:**
```bash
docker build -t smart-meeting-scheduler . && docker run -p 8000:8000 \
  -e OPENAI_API_KEY="your-api-key" \
  smart-meeting-scheduler
```

### API Endpoints

- `GET /` - Environment information
- `GET /tasks` - List available tasks
- `POST /reset` - Reset environment with specified task
- `POST /step` - Execute one step
- `GET /state` - Get current environment state
- `GET /validate` - Validate environment compliance
- `GET /health` - Health check

### Example Usage

```python
import asyncio
from src.environment import SmartMeetingSchedulerEnv
from src.tasks import TaskRegistry

async def main():
    # Get task configuration
    tasks = TaskRegistry.get_all_tasks()
    task_config = tasks["easy"]
    
    # Create environment
    env = SmartMeetingSchedulerEnv(task_config)
    
    # Reset environment
    result = env.reset()
    print("Initial observation:", result.observation)
    
    # Take an action
    from src.models import SchedulingAction, ScheduleActionType, Action
    action = SchedulingAction(action_type=ScheduleActionType.LIST_MEETINGS)
    result = env.step(Action(**action.model_dump()))
    
    print("Reward:", result.reward)
    print("Done:", result.done)
    
    close_result = env.close()
    if hasattr(close_result, "__await__"):
        await close_result

asyncio.run(main())
```

## Evaluation and Scoring

### Performance Metrics

The environment evaluates agents on multiple dimensions:

| Metric | Description | Calculation |
|---------|-------------|-------------|
| **Conflict Rate** | % of meetings with overlapping participants | `conflicts / total_meetings` |
| **Satisfaction Score** | Participant preferences met | `preferred_slots / total_slots` |
| **Efficiency Score** | Time optimization quality | `optimal_time_used / total_time` |
| **Business Hours Compliance** | % within working hours | `business_hours_compliant / total_meetings` |
| **Priority Handling** | High-priority meeting success rate | `high_priority_scheduled / total_high_priority` |
| **Scheduling Success Rate** | Overall meetings successfully scheduled | `scheduled_meetings / total_meetings` |

### Episode Definition

Each episode consists of scheduling all meetings for a given scenario.
The episode terminates when:
- All meetings are scheduled, or
- Maximum steps reached

### Sample Episode

**Initial State:**
- 5 participants with varying availability and preferences
- 2 meetings requiring scheduling
- 1 high-priority client call, 1 team standup

**Agent Actions:**
1. `list_meetings` - Agent discovers 2 pending meetings
2. `check_availability:person_1,person_2,person_3` - Checks availability for client call
3. `schedule_meeting:meeting_1,2024-01-15T10:00:00,2024-01-15T10:30:00` - Schedules client call

**Result:**
- Successfully scheduled high-priority meeting
- No conflicts detected
- Reward: +0.62 (base +0.5, efficiency +0.12)
- Step: 3/40

**Final Episode Score: 0.78**

### Failure Case Example

Agent schedules a meeting at 8 PM:

**Violations:**
- Outside business hours ❌
- High-priority participant unavailable ❌

**Reward Breakdown:**
- Base: +0.2 (partial success)
- Business hours penalty: -0.2
- High-priority penalty: -0.3

**Final Score: 0.0**

This demonstrates the grader's robustness in penalizing unrealistic scheduling decisions.

### Scoring Formula

```
Final Score = Base Score + Efficiency Bonus + Preference Bonus + Priority Bonus + Timezone Bonus - Conflict Penalty
```

- **Base Score**: Scheduled meetings / Total meetings
- **Efficiency Bonus**: max(0, 1 - steps_used/max_steps) × 0.2
- **Preference Bonus**: Up to 0.2 for meeting preferences
- **Priority Bonus**: Up to 0.2 for prioritizing important meetings
- **Timezone Bonus**: Up to 0.1 for global coordination
- **Conflict Penalty**: 0.1 per conflict (max 0.5)

### Baseline Performance

Expected baseline scores for different model capabilities:
- **Random Agent**: ~0.1-0.2
- **Rule-based Agent**: ~0.3-0.5
- **LLM Agent (GPT-3.5)**: ~0.4-0.6
- **LLM Agent (GPT-4)**: ~0.5-0.7
- **Advanced Agent**: ~0.7-0.9

## Development and Testing

### Running Tests

```bash
# Test task configurations
python src/tasks.py

# Validate OpenEnv compliance
openenv validate

# Run full validation
curl -fsSL https://raw.githubusercontent.com/<owner>/<repo>/main/scripts/validate-submission.sh | bash -s -- <ping_url>
```

### Code Structure

```
smart-meeting-scheduler/
├── src/
│   ├── __init__.py
│   ├── models.py          # Pydantic models for actions, observations, rewards
│   ├── environment.py     # Core environment implementation
│   └── tasks.py           # Task configurations and graders
├── server/
│   └── app.py            # FastAPI server for OpenEnv interface
├── inference.py          # Baseline inference script
├── requirements.txt      # Python dependencies
├── Dockerfile           # Container configuration
├── openenv.yaml         # OpenEnv specification
└── README.md            # This file
```

## Hugging Face Spaces Deployment

This environment is designed to deploy to Hugging Face Spaces:

1. **Create a new Space** with the "OpenEnv" tag
2. **Push the repository** to your Space
3. **Set environment variables** in the Space settings
4. **Wait for deployment** - the environment will be available at your Space URL

The deployment includes:
- Automatic Docker containerization
- OpenEnv API compliance
- Health monitoring
- Scalable serving

## Contributing

Contributions are welcome! Please ensure:

1. All code follows the existing style
2. New features include tests
3. OpenEnv compliance is maintained
4. Documentation is updated

## License

MIT License - see LICENSE file for details.

## Citation

If you use this environment in your research, please cite:

```
@software{smart_meeting_scheduler_2024,
  title={Smart Meeting Scheduler Environment},
  author={OpenEnv Competition},
  year={2024},
  url={https://huggingface.co/spaces/your-username/smart-meeting-scheduler}
}
```
#   M e e t i n g _ S c h e d u l e r  
 