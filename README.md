# tokio-simple-fixed-scheduler

Simple scheduler structure, accepts an event type along with events and produces a async stream
that produces the event type each time the fixed interval occurs.

Uses tokio and chrono to sleep until the fixed interval is reached.

Providing the events as a stream makes managing them easier than other solutions which
require calls backs and other complex handling.

```rust
use chrono::Utc;
use futures::StreamExt;
use tokio_simple_fixed_scheduler::{SchedulerEventStream, SchedulerQueueEvent};

#[derive(Debug, PartialEq, Eq, PartialOrd, Ord, Clone, Copy)]
pub enum BackgroundEvent {
    TestEventHourly,
    TestEventMinutely,
}

#[tokio::main]
async fn main() {
    let events = vec![
        SchedulerQueueEvent {
            event: BackgroundEvent::TestEventHourly,
            interval: 60 * 60, // Run the event every hour
        },
        SchedulerQueueEvent {
            event: BackgroundEvent::TestEventMinutely,
            interval: 60, // Run the event every minute
        },
    ];

    let mut events = SchedulerEventStream::new(events);
    while let Some(event) = events.next().await {
        match event {
            BackgroundEvent::TestEventHourly => {
                // Run the hourly code
            }

            BackgroundEvent::TestEventMinutely => {
                // Run the per minute code
            }
        }
    }
}
```
