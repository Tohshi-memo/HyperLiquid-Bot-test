# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T14:37:38.975470+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.031` n `13`; crypto_alt avg `0.2214` n `240`; crypto_major avg `0.2531` n `8`; equity avg `0.0495` n `206`; fx avg `-0.0005` n `6`; index avg `0.004` n `27`; metal avg `-0.0035` n `21`; unknown avg `-0.1061` n `1369`
- 1h: commodity avg `0.0326` n `13`; crypto_alt avg `0.682` n `240`; crypto_major avg `0.8945` n `8`; equity avg `0.1572` n `206`; fx avg `-0.0088` n `6`; index avg `0.0081` n `27`; metal avg `0.0099` n `21`; unknown avg `4.0648` n `1349`
- 4h: commodity avg `0.0479` n `13`; crypto_alt avg `-0.016` n `240`; crypto_major avg `0.1032` n `8`; equity avg `-0.0044` n `206`; fx avg `-0.0119` n `6`; index avg `-0.0026` n `27`; metal avg `0.0067` n `21`; unknown avg `4.3864` n `1331`
- 24h: commodity avg `-0.0117` n `13`; crypto_alt avg `0.1836` n `240`; crypto_major avg `0.2583` n `8`; equity avg `0.4988` n `203`; fx avg `-0.0356` n `6`; index avg `0.0177` n `27`; metal avg `0.0485` n `21`; unknown avg `52.3973` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
