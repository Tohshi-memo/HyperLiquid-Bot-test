# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T07:52:31.400418+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0043` n `13`; crypto_alt avg `0.0274` n `240`; crypto_major avg `-0.0329` n `8`; equity avg `0.0055` n `206`; fx avg `0.0008` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.0352` n `1369`
- 1h: commodity avg `-0.0147` n `13`; crypto_alt avg `0.1114` n `240`; crypto_major avg `0.3296` n `8`; equity avg `0.0287` n `206`; fx avg `-0.0051` n `6`; index avg `0.0047` n `27`; metal avg `0.0076` n `21`; unknown avg `0.6092` n `1347`
- 4h: commodity avg `-0.0088` n `13`; crypto_alt avg `0.4392` n `240`; crypto_major avg `0.4132` n `8`; equity avg `0.1132` n `206`; fx avg `0.0185` n `6`; index avg `0.011` n `27`; metal avg `0.0224` n `21`; unknown avg `126.333` n `1293`
- 24h: commodity avg `-0.0966` n `13`; crypto_alt avg `-0.1445` n `240`; crypto_major avg `0.4372` n `8`; equity avg `0.4553` n `203`; fx avg `-0.0281` n `6`; index avg `0.0103` n `27`; metal avg `0.0572` n `21`; unknown avg `158.7841` n `1025`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
