# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T08:07:33.189198+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.018` n `13`; crypto_alt avg `-0.0206` n `240`; crypto_major avg `0.0182` n `8`; equity avg `0.0012` n `206`; fx avg `-0.0008` n `6`; index avg `-0.0017` n `27`; metal avg `0.0077` n `21`; unknown avg `-0.2067` n `1313`
- 1h: commodity avg `0.0035` n `13`; crypto_alt avg `-0.0429` n `240`; crypto_major avg `0.1495` n `8`; equity avg `-0.0009` n `206`; fx avg `-0.0059` n `6`; index avg `0.0032` n `27`; metal avg `0.0179` n `21`; unknown avg `-0.2126` n `1305`
- 4h: commodity avg `0.0069` n `13`; crypto_alt avg `0.329` n `240`; crypto_major avg `0.2852` n `8`; equity avg `0.0898` n `206`; fx avg `0.0183` n `6`; index avg `0.0088` n `27`; metal avg `0.027` n `21`; unknown avg `1.3732` n `1283`
- 24h: commodity avg `-0.0764` n `13`; crypto_alt avg `-0.0038` n `240`; crypto_major avg `0.4852` n `8`; equity avg `0.4461` n `203`; fx avg `-0.0289` n `6`; index avg `0.0093` n `27`; metal avg `0.0637` n `21`; unknown avg `155.4472` n `1047`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
