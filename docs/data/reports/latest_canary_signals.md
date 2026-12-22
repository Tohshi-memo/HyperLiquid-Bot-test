# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T02:52:57.153743+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0273` n `13`; crypto_alt avg `0.0618` n `240`; crypto_major avg `-0.029` n `8`; equity avg `-0.0503` n `188`; fx avg `0.0039` n `6`; index avg `0.0086` n `27`; metal avg `-0.0665` n `21`; unknown avg `1.3318` n `1286`
- 1h: commodity avg `0.0665` n `13`; crypto_alt avg `0.3855` n `240`; crypto_major avg `0.5847` n `8`; equity avg `-0.2615` n `188`; fx avg `0.0154` n `6`; index avg `-0.0136` n `27`; metal avg `-0.0564` n `21`; unknown avg `1.733` n `1272`
- 4h: commodity avg `-0.0304` n `13`; crypto_alt avg `-0.0358` n `240`; crypto_major avg `0.1549` n `8`; equity avg `-0.1301` n `188`; fx avg `0.0325` n `6`; index avg `-0.0257` n `27`; metal avg `-0.0621` n `21`; unknown avg `4.2717` n `1242`
- 24h: commodity avg `0.1927` n `13`; crypto_alt avg `-1.8655` n `240`; crypto_major avg `-0.9878` n `8`; equity avg `-0.2878` n `187`; fx avg `-0.0189` n `6`; index avg `-0.0229` n `27`; metal avg `-0.31` n `21`; unknown avg `0.6364` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
