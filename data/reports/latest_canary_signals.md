# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T04:37:35.560950+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0033` n `13`; crypto_alt avg `-0.1104` n `240`; crypto_major avg `-0.2074` n `8`; equity avg `-0.0047` n `206`; fx avg `0.0` n `6`; index avg `0.0028` n `27`; metal avg `0.0019` n `21`; unknown avg `0.3883` n `1371`
- 1h: commodity avg `-0.0095` n `13`; crypto_alt avg `-0.1445` n `240`; crypto_major avg `-0.1265` n `8`; equity avg `0.0135` n `206`; fx avg `-0.0039` n `6`; index avg `0.0018` n `27`; metal avg `0.0063` n `21`; unknown avg `132.8788` n `1223`
- 4h: commodity avg `-0.0395` n `13`; crypto_alt avg `-0.1504` n `240`; crypto_major avg `-0.2591` n `8`; equity avg `0.0498` n `206`; fx avg `-0.029` n `6`; index avg `-0.0007` n `27`; metal avg `0.0205` n `21`; unknown avg `133.345` n `1219`
- 24h: commodity avg `-0.0784` n `13`; crypto_alt avg `-0.7183` n `240`; crypto_major avg `0.2906` n `8`; equity avg `0.6168` n `203`; fx avg `-0.0509` n `6`; index avg `0.0013` n `27`; metal avg `0.0439` n `21`; unknown avg `157.5423` n `1023`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
