# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T16:37:30.681529+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0352` n `13`; crypto_alt avg `-0.1614` n `240`; crypto_major avg `-0.1197` n `8`; equity avg `-0.0064` n `206`; fx avg `0.0078` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0185` n `21`; unknown avg `0.098` n `1357`
- 1h: commodity avg `-0.0175` n `13`; crypto_alt avg `-0.0482` n `240`; crypto_major avg `-0.0926` n `8`; equity avg `-0.062` n `206`; fx avg `0.0091` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0023` n `21`; unknown avg `-0.1787` n `1317`
- 4h: commodity avg `-0.0134` n `13`; crypto_alt avg `-0.0789` n `240`; crypto_major avg `0.0795` n `8`; equity avg `0.0019` n `206`; fx avg `-0.0189` n `6`; index avg `-0.0001` n `27`; metal avg `0.0328` n `21`; unknown avg `1.2883` n `1315`
- 24h: commodity avg `-0.0625` n `13`; crypto_alt avg `0.2626` n `240`; crypto_major avg `0.2294` n `8`; equity avg `0.3892` n `203`; fx avg `-0.0386` n `6`; index avg `0.0218` n `27`; metal avg `0.0753` n `21`; unknown avg `2.5382` n `1039`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
