# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T17:37:42.056765+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0791` n `13`; crypto_alt avg `-0.0624` n `240`; crypto_major avg `-0.0976` n `8`; equity avg `0.0033` n `188`; fx avg `-0.002` n `6`; index avg `-0.0082` n `27`; metal avg `-0.0243` n `21`; unknown avg `0.102` n `1368`
- 1h: commodity avg `0.01` n `13`; crypto_alt avg `-0.4419` n `240`; crypto_major avg `-0.6828` n `8`; equity avg `-0.3715` n `188`; fx avg `0.0118` n `6`; index avg `-0.0321` n `27`; metal avg `-0.097` n `21`; unknown avg `0.7636` n `1350`
- 4h: commodity avg `-0.0064` n `13`; crypto_alt avg `-0.6893` n `240`; crypto_major avg `-0.4756` n `8`; equity avg `-0.6945` n `188`; fx avg `-0.0374` n `6`; index avg `-0.0228` n `27`; metal avg `0.0405` n `21`; unknown avg `0.5061` n `1336`
- 24h: commodity avg `0.9127` n `13`; crypto_alt avg `-1.234` n `240`; crypto_major avg `-0.9389` n `8`; equity avg `-3.2017` n `188`; fx avg `0.0615` n `6`; index avg `-0.2419` n `27`; metal avg `-0.3491` n `21`; unknown avg `1.0961` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1298`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1247`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1221`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
