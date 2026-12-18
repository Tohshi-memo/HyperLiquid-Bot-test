# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T10:22:31.150712+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.5388` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0117` n `13`; crypto_alt avg `0.0071` n `240`; crypto_major avg `-0.0433` n `8`; equity avg `-0.0063` n `170`; fx avg `-0.0005` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0016` n `21`; unknown avg `-0.0731` n `1279`
- 1h: commodity avg `0.1047` n `13`; crypto_alt avg `-0.1727` n `240`; crypto_major avg `-0.3928` n `8`; equity avg `-0.0116` n `170`; fx avg `0.0108` n `6`; index avg `-0.0049` n `27`; metal avg `-0.0667` n `21`; unknown avg `-0.0616` n `1261`
- 4h: commodity avg `-0.1572` n `13`; crypto_alt avg `-0.7398` n `240`; crypto_major avg `-0.8458` n `8`; equity avg `0.693` n `170`; fx avg `0.09` n `6`; index avg `0.0945` n `27`; metal avg `-0.2531` n `21`; unknown avg `-0.2442` n `1163`
- 24h: commodity avg `-0.2335` n `13`; crypto_alt avg `0.5544` n `240`; crypto_major avg `-1.0728` n `8`; equity avg `1.2264` n `170`; fx avg `0.0107` n `6`; index avg `0.193` n `27`; metal avg `-0.2784` n `21`; unknown avg `280.7115` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
