# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T04:07:33.484014+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0017` n `13`; crypto_alt avg `-0.0786` n `240`; crypto_major avg `-0.0918` n `8`; equity avg `-0.0223` n `198`; fx avg `-0.0027` n `6`; index avg `-0.0006` n `27`; metal avg `0.0063` n `21`; unknown avg `0.0338` n `1336`
- 1h: commodity avg `0.001` n `13`; crypto_alt avg `0.1131` n `240`; crypto_major avg `0.0584` n `8`; equity avg `-0.0489` n `198`; fx avg `-0.0017` n `6`; index avg `-0.0078` n `27`; metal avg `0.0028` n `21`; unknown avg `-0.4116` n `1340`
- 4h: commodity avg `-0.0818` n `13`; crypto_alt avg `-0.0095` n `240`; crypto_major avg `0.2111` n `8`; equity avg `-0.2169` n `198`; fx avg `-0.02` n `6`; index avg `-0.0165` n `27`; metal avg `-0.0187` n `21`; unknown avg `-1.0821` n `1332`
- 24h: commodity avg `-0.4549` n `13`; crypto_alt avg `2.3769` n `240`; crypto_major avg `2.6799` n `8`; equity avg `0.7428` n `198`; fx avg `0.0206` n `6`; index avg `0.0094` n `27`; metal avg `0.12` n `21`; unknown avg `0.7236` n `1098`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0563`, n `668`, weak_sample_signal
