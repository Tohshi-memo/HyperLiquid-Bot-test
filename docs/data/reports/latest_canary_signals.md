# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T17:00:02.337241+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0356` n `13`; crypto_alt avg `-0.2024` n `240`; crypto_major avg `-0.0926` n `8`; equity avg `-0.2356` n `188`; fx avg `0.0097` n `6`; index avg `-0.0185` n `27`; metal avg `-0.011` n `21`; unknown avg `-0.0525` n `1348`
- 1h: commodity avg `-0.0855` n `13`; crypto_alt avg `-0.5804` n `240`; crypto_major avg `-0.1997` n `8`; equity avg `-0.2485` n `188`; fx avg `-0.0042` n `6`; index avg `-0.0104` n `27`; metal avg `-0.0836` n `21`; unknown avg `0.4957` n `1350`
- 4h: commodity avg `-0.139` n `13`; crypto_alt avg `-0.4735` n `240`; crypto_major avg `0.0184` n `8`; equity avg `-0.3095` n `188`; fx avg `-0.0014` n `6`; index avg `0.0504` n `27`; metal avg `0.2021` n `21`; unknown avg `-0.1712` n `1330`
- 24h: commodity avg `0.8857` n `13`; crypto_alt avg `-1.3014` n `240`; crypto_major avg `-0.7243` n `8`; equity avg `-2.7392` n `188`; fx avg `0.0629` n `6`; index avg `-0.1947` n `27`; metal avg `-0.2669` n `21`; unknown avg `2.511` n `994`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1263`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
