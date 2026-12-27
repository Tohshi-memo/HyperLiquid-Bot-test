# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T16:52:45.679862+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.03` n `13`; crypto_alt avg `-0.0309` n `240`; crypto_major avg `0.0196` n `8`; equity avg `-0.0081` n `206`; fx avg `-0.0008` n `6`; index avg `-0.0022` n `27`; metal avg `0.0011` n `21`; unknown avg `0.7854` n `1367`
- 1h: commodity avg `0.0078` n `13`; crypto_alt avg `-0.1478` n `240`; crypto_major avg `-0.1398` n `8`; equity avg `-0.0549` n `206`; fx avg `0.0083` n `6`; index avg `-0.0066` n `27`; metal avg `0.0028` n `21`; unknown avg `0.1154` n `1317`
- 4h: commodity avg `0.0187` n `13`; crypto_alt avg `-0.1041` n `240`; crypto_major avg `0.0379` n `8`; equity avg `0.0051` n `206`; fx avg `-0.0188` n `6`; index avg `0.0008` n `27`; metal avg `0.0345` n `21`; unknown avg `1.1427` n `1313`
- 24h: commodity avg `-0.0428` n `13`; crypto_alt avg `0.1565` n `240`; crypto_major avg `0.2425` n `8`; equity avg `0.4356` n `206`; fx avg `-0.0394` n `6`; index avg `0.0185` n `27`; metal avg `0.0758` n `21`; unknown avg `1.8559` n `1037`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
