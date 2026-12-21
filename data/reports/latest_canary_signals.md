# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T00:07:27.310503+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0089` n `13`; crypto_alt avg `0.0511` n `240`; crypto_major avg `-0.0109` n `8`; equity avg `-0.2541` n `170`; fx avg `0.0014` n `6`; index avg `-0.0278` n `27`; metal avg `0.0082` n `21`; unknown avg `0.0616` n `1257`
- 1h: commodity avg `0.0095` n `13`; crypto_alt avg `0.28` n `240`; crypto_major avg `0.3126` n `8`; equity avg `-0.075` n `170`; fx avg `0.0185` n `6`; index avg `-0.0143` n `27`; metal avg `0.0931` n `21`; unknown avg `0.2606` n `1255`
- 4h: commodity avg `-0.0522` n `13`; crypto_alt avg `-1.1206` n `240`; crypto_major avg `-0.9947` n `8`; equity avg `-0.1655` n `170`; fx avg `-0.0428` n `6`; index avg `-0.0028` n `27`; metal avg `0.2241` n `21`; unknown avg `222.1892` n `1087`
- 24h: commodity avg `-0.0748` n `13`; crypto_alt avg `-2.1831` n `240`; crypto_major avg `-1.0138` n `8`; equity avg `-0.3611` n `170`; fx avg `-0.0379` n `6`; index avg `-0.0159` n `27`; metal avg `0.2285` n `21`; unknown avg `0.3159` n `1002`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0564`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
