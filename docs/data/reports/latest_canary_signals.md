# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T21:52:30.052511+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0025` n `13`; crypto_alt avg `0.1524` n `240`; crypto_major avg `0.1525` n `8`; equity avg `-0.0008` n `206`; fx avg `0.0031` n `6`; index avg `0.0023` n `27`; metal avg `0.0011` n `21`; unknown avg `0.5063` n `1371`
- 1h: commodity avg `-0.0387` n `13`; crypto_alt avg `-0.3941` n `240`; crypto_major avg `-0.3481` n `8`; equity avg `-0.0884` n `206`; fx avg `0.0004` n `6`; index avg `-0.003` n `27`; metal avg `-0.0018` n `21`; unknown avg `1.5716` n `1271`
- 4h: commodity avg `0.0039` n `13`; crypto_alt avg `-0.3048` n `240`; crypto_major avg `-0.2468` n `8`; equity avg `0.174` n `206`; fx avg `-0.0108` n `6`; index avg `0.006` n `27`; metal avg `0.0008` n `21`; unknown avg `4.0285` n `1207`
- 24h: commodity avg `-0.1244` n `13`; crypto_alt avg `-1.0877` n `240`; crypto_major avg `-1.1606` n `8`; equity avg `-0.0382` n `203`; fx avg `0.0343` n `6`; index avg `-0.0122` n `27`; metal avg `-0.0333` n `21`; unknown avg `111.3627` n `1041`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
