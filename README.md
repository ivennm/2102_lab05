# 2102_lab05
# Flask Publish–Subscribe System

A simple HTTP-based publish–subscribe demo built with **Python Flask**.  
Implements basic endpoints for adding, removing, listing, and notifying subscribers.

---

## Overview

This project simulates a **pub–sub pattern** using HTTP.  
Subscribers (with a name and URL) can be added or removed dynamically.  
A `publish` endpoint notifies all subscribers when a new subject is published.

All subscriber data is stored in memory on the server.
