# Exercise 8. Server requests

## Problem Statement

Compute total arrivals and average rate and compare endpoint rates.

## Theoretical Background and Concepts

Integrate a rate over time to get the accumulated quantity, then divide by elapsed time for the average.

## Detailed Step-by-Step Solution

The total is $[100t+10t^2]_0^5=500+250=750$ requests. The mean is $750/5=150$ requests per minute. The endpoints are $100$ and $200$ requests per minute, placing the mean halfway between them.

## Verification and Consistency Checks

The rate graph is linear, so its trapezoid area is $5(100+200)/2=750$ requests.
