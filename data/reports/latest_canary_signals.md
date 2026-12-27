# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T21:22:30.594001+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0249` n `13`; crypto_alt avg `0.1347` n `240`; crypto_major avg `-0.0974` n `8`; equity avg `0.0137` n `206`; fx avg `-0.0009` n `6`; index avg `0.0008` n `27`; metal avg `-0.0084` n `21`; unknown avg `12.87` n `1371`
- 1h: commodity avg `0.0275` n `13`; crypto_alt avg `-0.5478` n `240`; crypto_major avg `-0.8222` n `8`; equity avg `-0.0868` n `206`; fx avg `-0.0006` n `6`; index avg `-0.0001` n `27`; metal avg `-0.069` n `21`; unknown avg `3.1036` n `1257`
- 4h: commodity avg `0.0206` n `13`; crypto_alt avg `-0.485` n `240`; crypto_major avg `-0.3332` n `8`; equity avg `-0.069` n `206`; fx avg `0.0098` n `6`; index avg `0.0065` n `27`; metal avg `0.005` n `21`; unknown avg `3.3081` n `1217`
- 24h: commodity avg `-0.0421` n `13`; crypto_alt avg `-0.1479` n `240`; crypto_major avg `0.0706` n `8`; equity avg `0.1583` n `206`; fx avg `-0.0131` n `6`; index avg `0.0215` n `27`; metal avg `0.0895` n `21`; unknown avg `167.1027` n `1035`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1208`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0701`, n `668`, weak_sample_signal
