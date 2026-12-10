# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T23:52:26.631768+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4731` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0382` n `13`; crypto_alt avg `-0.0592` n `240`; crypto_major avg `-0.1571` n `8`; equity avg `-0.2124` n `169`; fx avg `0.0032` n `6`; index avg `-0.0363` n `27`; metal avg `-0.0798` n `21`; unknown avg `-0.0594` n `1274`
- 1h: commodity avg `-0.0477` n `13`; crypto_alt avg `0.0406` n `240`; crypto_major avg `-0.1114` n `8`; equity avg `-0.4002` n `169`; fx avg `-0.0228` n `6`; index avg `-0.0385` n `27`; metal avg `-0.0991` n `21`; unknown avg `-0.2636` n `1222`
- 4h: commodity avg `-0.1963` n `13`; crypto_alt avg `-1.3481` n `240`; crypto_major avg `-1.611` n `8`; equity avg `-1.5897` n `169`; fx avg `-0.0389` n `6`; index avg `-0.1379` n `27`; metal avg `-0.3296` n `21`; unknown avg `252.6885` n `1134`
- 24h: commodity avg `-0.0369` n `13`; crypto_alt avg `-2.729` n `240`; crypto_major avg `-4.7952` n `8`; equity avg `-5.7599` n `169`; fx avg `-0.196` n `6`; index avg `-0.6112` n `27`; metal avg `-1.4916` n `21`; unknown avg `582.3498` n `1010`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1499`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1371`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
