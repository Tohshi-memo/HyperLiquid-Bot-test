# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T13:07:35.261315+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0099` n `13`; crypto_alt avg `0.0674` n `240`; crypto_major avg `0.0272` n `8`; equity avg `0.0054` n `206`; fx avg `0.0` n `6`; index avg `0.0011` n `27`; metal avg `0.0028` n `21`; unknown avg `-0.0401` n `1347`
- 1h: commodity avg `0.0068` n `13`; crypto_alt avg `-0.0305` n `240`; crypto_major avg `-0.1444` n `8`; equity avg `0.0276` n `206`; fx avg `0.0109` n `6`; index avg `-0.0026` n `27`; metal avg `0.0011` n `21`; unknown avg `-0.4728` n `1347`
- 4h: commodity avg `0.0013` n `13`; crypto_alt avg `0.0189` n `240`; crypto_major avg `0.0193` n `8`; equity avg `0.064` n `206`; fx avg `0.0138` n `6`; index avg `0.0103` n `27`; metal avg `0.0128` n `21`; unknown avg `1.393` n `1327`
- 24h: commodity avg `-0.0377` n `13`; crypto_alt avg `0.186` n `240`; crypto_major avg `0.2465` n `8`; equity avg `0.4578` n `203`; fx avg `0.0002` n `6`; index avg `0.0106` n `27`; metal avg `0.0522` n `21`; unknown avg `-0.0779` n `1049`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
